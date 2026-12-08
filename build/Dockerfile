# J-Jobs
#
# Copyright (c) LG CNS and/or its affiliates. All rights reserved.

# Pull base image
# ---------------
FROM amazonlinux:2023 as base

# Maintainer
# ----------
MAINTAINER J-Jobs <j-jobs@lgcns.com>

# Environment variables
# ------------------------------------------------------------
ENV INSTALL_FILE=jjob_installer_linux_x64.sh \
    JJOBS_BASE=/engn001/jjobs \
    WORKING_DIR=/working

#Environment variables - port
# ------------------------------------------------------------
ENV MANAGER_WEB_PORT=7065 \
    SERVER_WEB_PORT=7075 \
    SERVER_TCP_PORT=17075

# Environment variables - log
# ------------------------------------------------------------
ENV LOGS_BASE=/logs001/jjobs \
    LOG_KEEP_DATE=5 \
    LOG_DELETE_YN=Y

# Environment variables - meta db
# -------------------------------------------------------------
ENV JDBC_URL=jdbc:postgresql://127.0.0.1:7432/jjobs \
    DB_TYPE=postgres \
    DB_IP=127.0.0.1 \
    DB_PORT=7432 \
    DB_USER=jjobs \
    DB_PASSWD=jjobs1234

# Environment variables - server
# -------------------------------------------------------------
ENV JJOBS_SERVER_IP=127.0.0.1 \
    JJOB_SERVICE_NAME=jjobs.default.svc.cluster.local

# Environment variables - agent
# -------------------------------------------------------------
ENV AGENT_GROUP_ID=0

# Environment variables - install option
# -------------------------------------------------------------
ENV ON_BOOT=yes \
    INSTALL_KIND=F

# Install Util
# -------------------------------------------------------------
RUN dnf update -y && dnf clean all \
    && dnf -y install wget \
    openssh-server openssh-clients \
    hostname \
    tar \
    ncurses \
    net-tools \
    zip unzip \
    procps \
    telnet \
    fontconfig \
    #iptables \
    bind-utils \
    passwd \
    vim vim-minimal
#RUN mkdir /var/run/sshd
#RUN ssh-keygen -t rsa -f /etc/ssh/ssh_host_rsa_key -N ''

# Add User : jjobs
# -------------------------------------------------------------
#RUN groupadd jjobs
#RUN useradd jjobs -g jjobs
#RUN echo 'jjobs1234' | passwd --stdin root
#RUN echo 'jjobs1234' | passwd --stdin jjobs
RUN mkdir -p $JJOBS_BASE \
    && mkdir -p /data001/jjobs \
    && mkdir -p $LOGS_BASE \
    && mkdir -p /install \
    && mkdir -p $WORKING_DIR
#RUN chown -R jjobs:jjobs $JJOBS_BASE
#RUN chown -R jjobs:jjobs /data001
#RUN chown -R jjobs:jjobs $LOGS_BASE
#RUN chown -R jjobs:jjobs $WORKING_DIR

# AWS CLI 비대화형 환경 설정
# -------------------------------------------------------------
# 컨테이너처럼 TTY가 없는 환경에서 AWS CLI v2가 less 등의 pager로 stdout을 감싸 hang/출력 깨짐이 발생하는 것을 방지한다.
# kubectl exec credential plugin이 호출하는 `aws eks get-token`의 JSON 출력 정합성 보장에도 필수.
ENV AWS_PAGER=""

# aws-cli
# -------------------------------------------------------------
RUN curl https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o awscliv2.zip \
    && unzip awscliv2.zip \
    && ./aws/install

# kubectl
# -------------------------------------------------------------
RUN curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl \
    && chmod +x ./kubectl \
    && mv ./kubectl /usr/local/bin

# jq (CVE-2026-32316 대응: 공식 정적 바이너리 사용)
# -------------------------------------------------------------
RUN curl -LO https://github.com/jqlang/jq/releases/download/jq-1.8.2/jq-linux-amd64 \
    && chmod +x ./jq-linux-amd64 \
    && mv ./jq-linux-amd64 /usr/local/bin/jq

# KR language pack
# -------------------------------------------------------------
RUN dnf install -y glibc-langpack-ko

# JJOBS-10988: libbrotli 보안 패치 (CVE-2026-111497)
# 전체 OS 갱신 없이 수정 패키지가 제공되는 저장소에서 libbrotli만 갱신한다.
RUN dnf install -y libbrotli-1.1.0-1.amzn2023.0.2 \
    --releasever=2023.12.20261026 \
    --setopt=amazonlinux.skip_if_unavailable=False \
    && dnf clean all

# timezone setting
RUN ln -snf /usr/share/zoneinfo/Asia/Seoul /etc/localtime

# Copy files needed during both installation and runtime
# -------------
COPY xml/web_redis.xml $WORKING_DIR/
COPY xml/context-manager_redis.xml $WORKING_DIR/
COPY shell/entrypoint.sh /entrypoint.sh
COPY shell/pre-stop.sh /pre-stop.sh
COPY shell/post-start.sh /post-start.sh
COPY shell/install-jjobs.sh shell/after-install.sh $WORKING_DIR/
COPY shell/install-agent.sh $WORKING_DIR/
COPY shell/start-all.sh shell/stop-all.sh $WORKING_DIR/
COPY shell/sample-shell.sh $WORKING_DIR/
COPY shell/agent-healthcheck.sh $WORKING_DIR/
COPY shell/network-status-check.sh $WORKING_DIR/
COPY shell/readiness.sh $WORKING_DIR/
COPY shell/liveness.sh $WORKING_DIR/
COPY shell/tail-agent-syslog.sh $WORKING_DIR/
COPY installer/jjob_installer_linux_x64.sh /install/

RUN chmod ug+x $WORKING_DIR/*.sh \
    && chmod ug+x /install/*.sh \
    && chmod ug+x /*.sh
#RUN chown -R jjobs:jjobs $WORKING_DIR
#RUN chown jjobs:jjobs /entrypoint.sh
# System-wide aliases (applies to root and any future user via /etc/skel/.bashrc)
COPY shell/jjobs-aliases.sh /etc/profile.d/jjobs-aliases.sh
RUN chmod 644 /etc/profile.d/jjobs-aliases.sh \
    && echo 'if [ -f /etc/bashrc ]; then . /etc/bashrc; fi' >> /root/.bashrc

VOLUME ["/logs001/jjobs"]

#USER jjobs
WORKDIR /home/jjobs

EXPOSE 22 7065
ENTRYPOINT ["/entrypoint.sh"]
