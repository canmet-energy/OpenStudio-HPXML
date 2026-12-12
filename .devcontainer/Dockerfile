FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

ARG OS_VERSION=3.11.0
ARG OS_SHA=241b8abb4d
ARG OS_URL=https://github.com/NatLabRockies/OpenStudio/releases/download

ENV DEBIAN_FRONTEND=noninteractive

# Corporate CAs (copied from the host by initializeCommand); must be installed
# before any download so TLS-inspecting proxies are trusted.
COPY certs/ /tmp/certs/
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates \
    && for f in /tmp/certs/*.crt /tmp/certs/*.pem; do \
         [ -f "$f" ] && cp "$f" "/usr/local/share/ca-certificates/$(basename "${f%.*}").crt"; \
       done; \
    update-ca-certificates && rm -rf /tmp/certs /var/lib/apt/lists/*

ENV SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt \
    CURL_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt \
    REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt \
    NODE_EXTRA_CA_CERTS=/etc/ssl/certs/ca-certificates.crt

# OpenStudio (bundles Ruby + EnergyPlus); version matches .github/workflows/config.yml
RUN apt-get update && apt-get install -y --no-install-recommends wget unzip git python3-pip python3-sphinx-rtd-theme \
    && wget -q -O /tmp/OpenStudio.deb "${OS_URL}/v${OS_VERSION}/OpenStudio-${OS_VERSION}+${OS_SHA}-Ubuntu-24.04-x86_64.deb" \
    && apt-get install -y /tmp/OpenStudio.deb \
    && rm -rf /tmp/OpenStudio.deb /var/lib/apt/lists/*
