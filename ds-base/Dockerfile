FROM ubuntu:24.04 AS base

RUN apt-get update && \
    apt-get install -y ca-certificates curl gnupg openjdk-21-jdk wget zip brotli && \
    mkdir -p /etc/apt/keyrings.d && \
    curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor -o /etc/apt/keyrings.d/nodesource.gpg && \
    echo "deb [signed-by=/etc/apt/keyrings.d/nodesource.gpg] https://deb.nodesource.com/node_20.x nodistro main" > /etc/apt/sources.list.d/nodesource.list && \
    apt-get update && \
    apt-get install -y nodejs && \
    npm install -g @yao-pkg/pkg grunt-cli && \
    rm -rf /var/lib/apt/lists/*
