FROM nginx:alpine
# Install curl and jq for healthchecks
RUN apk update && \
    apk add --no-cache curl jq && \
    rm -rf /var/cache/apk/*