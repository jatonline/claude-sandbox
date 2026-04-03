# Use the latest Ubuntu LTS version
FROM ubuntu:latest

# Install dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
  tinyproxy \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# Simple config that default blocks everything, unless you override
# /etc/tinyproxy/allow-domains
RUN cat <<'EOF' > /etc/tinyproxy/tinyproxy.conf
Port 8888
Allow 0.0.0.0/0
FilterURLs On
Filter "/etc/tinyproxy/allowed-domains"
FilterDefaultDeny Yes
EOF

RUN touch /etc/tinyproxy/allowed-domains

USER tinyproxy
CMD ["tinyproxy", "-d"]
