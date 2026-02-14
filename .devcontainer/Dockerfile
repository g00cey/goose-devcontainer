ARG OS_VERSION=${OS_VERSION:-bookworm}
ARG IMAGE=${IMAGE:-mcr.microsoft.com/devcontainers/base}
FROM ${IMAGE}:${OS_VERSION}
RUN apt update && apt install -y curl bzip2 libxcb-cursor0

RUN apt clean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
