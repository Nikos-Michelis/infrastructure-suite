# Monitoring Linux with Alloy
Grafana Alloy can be used to monitor Linux servers and containers. In this guide, we will show you how to deploy Grafana Alloy in a Docker environment to monitor Linux system metrics and logs. The setup consists of:

 - Node Exporter metrics for system performance monitoring
 - System logs collection with Loki

## 1. Prometheus Configuration (Receiver Side)
By default, Prometheus is a **pull-based** system (it scrapes targets). To allow **Grafana Alloy** to push metrics to it, we must enable the **Remote Write Receiver**. This transforms Prometheus into a storage endpoint.

Add the following flags to the Prometheus container command:

```yaml
command:
  - --web.enable-remote-write-receiver
  - --config.file=/etc/prometheus/prometheus.yml
```

---

## 2. Replacing Node Exporter with Alloy
In a traditional setup, you run a separate `node-exporter` binary. With **Grafana Alloy**, the exporter logic is built-in. Alloy runs an internal "Unix Exporter" component, collects the metrics, and pushes them to Prometheus.

### Why use `discovery.relabel`?
The `discovery.relabel` block does not "find" the data itself—it acts as a **metadata editor**. It takes the raw targets discovered by the internal exporter and "fixes" their labels (like `instance` and `job`) before they are processed. This ensures your Grafana dashboards can easily identify which machine the data came from.

### Configuration Example
The following block defines how the stream of data is labeled after it is discovered:

```hcl
// 1. The Internal Exporter (Replaces standalone node-exporter)
prometheus.exporter.unix "integrations_node_exporter" {
  // Enables the internal collection of CPU, Memory, Disk, etc.
}

// 2. The Relabeling Block (Metadata Editor)
discovery.relabel "integrations_node_exporter" {
  // INPUT: Look at the targets found by the internal Unix exporter above
  targets = prometheus.exporter.unix.integrations_node_exporter.targets

  rule {
    // Overwrite the 'instance' label with the actual machine hostname
    target_label = "instance"
    replacement  = constants.hostname
  }

  rule {
    // Assign a standard 'job' name for consistent querying in Grafana
    target_label = "job"
    replacement  = "integrations/node_exporter"
  }
}
```

---

### Key Takeaways
* **Prometheus:** Now acts as a **Passive Receiver** (via `--web.enable-remote-write-receiver`).
* **Grafana Alloy:** Acts as the **Active Scraper** and **Pusher**.
* **Relabeling:** Standardizes the data so that `instance="localhost:9100"` becomes `instance="my-server-name"`.

---

Great! Here is the final section to complete your `.md` note. This connects the **Relabeling** you just defined to the actual **Scraping** and **Sending** (Remote Write) process.

Add this to the bottom of your file to have a complete, working pipeline:

---

### 3. Scrape & Push Metrics
After relabeling the targets, Alloy needs to actually **scrape** them and **send** them to your Prometheus receiver.

```hcl
// 1. Scrape the relabeled targets
prometheus.scrape "integrations_node_exporter" {
  targets    = discovery.relabel.integrations_node_exporter.output
  forward_to = [prometheus.remote_write.local_prometheus.receiver]
}

// 2. Send the metrics to the Prometheus Remote Write Receiver
prometheus.remote_write "local_prometheus" {
  endpoint {
    url = "http://prometheus:9090/api/v1/write"
    
    // Optional: Add basic auth if your Prometheus is protected
    // basic_auth {
    //   username = "admin"
    //   password = "password"
    // }
  }
}
```

### Summary of the Flow:
1.  **`prometheus.exporter.unix`**: Generates raw metrics from the OS.
2.  **`discovery.relabel`**: Fixes the `instance` and `job` labels.
3.  **`prometheus.scrape`**: Actually "grabs" the data from the relabeled targets.
4.  **`prometheus.remote_write`**: Pushes the data over the network to your Prometheus container.

More about loki/alloy configuration depends on case [here](https://grafana.com/docs/alloy/latest/reference/components/loki/)

### Grafana Dashboard
 - [Servers OS Linux -> 1860](https://grafana.com/grafana/dashboards/1860-node-exporter-full/)
 - [Docker containers -> 19908](https://grafana.com/grafana/dashboards/19908-docker-container-monitoring-with-prometheus-and-cadvisor/)

