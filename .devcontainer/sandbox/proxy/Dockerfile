# TinyProxy is used to restrict access to URLs outside of the sandbox. Edit the
# `allowed-domains` file in the `.devcontainer` directory to control which URLs
# are accessible.

# Use the latest Ubuntu LTS version
FROM ubuntu:latest

# Install dependencies
RUN apt-get update \
  && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    tinyproxy \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# Simple config that default blocks everything except domains specified in
# /etc/tinyproxy/allowed-domains
RUN echo "Port 8888\nAllow 0.0.0.0/0\nFilterURLs On\nFilter \"/etc/tinyproxy/allowed-domains\"\nFilterDefaultDeny Yes" > /etc/tinyproxy/tinyproxy.conf

RUN touch /etc/tinyproxy/allowed-domains

USER tinyproxy
CMD ["tinyproxy", "-d"]
