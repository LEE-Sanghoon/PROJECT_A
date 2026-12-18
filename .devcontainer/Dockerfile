FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

ENV DEBIAN_FRONTEND=noninteractive

# 사용자 및 그룹 생성
RUN groupadd -g 1000 xmen && \
    useradd -m -u 1000 -g xmen -s /bin/bash xmen

# 작업 디렉터리 생성
RUN mkdir -p /workspace && \
    chown -R xmen:xmen /workspace

# 기본 사용자 지정
USER xmen
WORKDIR /workspace

RUN apt-get update && apt-get install -y \
    git \
    curl \
    wget \
    vim \
    nano \
    unzip \
    zip \
    tree \
    htop \
    jq \
    build-essential \
    ca-certificates \
    python3 \
    python3-pip \
    python3-venv \
    && pip3 install --upgrade pip \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
