# J-Jobs
#
# Copyright (c) LG CNS and/or its affiliates. All rights reserved.

# Pull base image
# ---------------
FROM amazonlinux:2023.12.20261217.0@sha256:420626b3a88df1e5f87b9edb925aabe5ba35d1637b7ada340221f84895b61586 AS base

# 재빌드 시 패키지 구성이 달라지지 않도록 저장소 릴리스를 함께 고정한다.
ARG AL2023_RELEASE=2023.12.20261217
ARG AWS_CLI_VERSION=2.43.5
ARG KUBECTL_VERSION=v1.36.8
ARG JQ_VERSION=1.8.2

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
RUN dnf upgrade -y --releasever=${AL2023_RELEASE} --setopt=amazonlinux.skip_if_unavailable=False \
    && dnf -y --releasever=${AL2023_RELEASE} --setopt=amazonlinux.skip_if_unavailable=False install wget \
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
    vim vim-minimal \
    glibc-langpack-ko \
    && dnf clean all \
    && rm -rf /var/cache/dnf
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
COPY keys/aws-cli.asc /tmp/aws-cli.asc
RUN curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64-${AWS_CLI_VERSION}.zip" -o awscliv2.zip \
    && curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64-${AWS_CLI_VERSION}.zip.sig" -o awscliv2.zip.sig \
    && mkdir -m 700 /tmp/aws-cli-gnupg \
    && gpg --batch --dearmor --output /tmp/aws-cli-gnupg/aws-cli.gpg /tmp/aws-cli.asc \
    && gpg --batch --homedir /tmp/aws-cli-gnupg --no-default-keyring \
       --keyring /tmp/aws-cli-gnupg/aws-cli.gpg --verify awscliv2.zip.sig awscliv2.zip \
    && unzip awscliv2.zip \
    && ./aws/install \
    && aws --version \
    && rm -rf awscliv2.zip awscliv2.zip.sig ./aws /tmp/aws-cli.asc /tmp/aws-cli-gnupg

# kubectl
# -------------------------------------------------------------
RUN curl -fsSL "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl" -o /tmp/kubectl \
    && curl -fsSL "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl.sha256" -o /tmp/kubectl.sha256 \
    && echo "$(cat /tmp/kubectl.sha256)  /tmp/kubectl" | sha256sum -c - \
    && install -m 755 /tmp/kubectl /usr/local/bin/kubectl \
    && kubectl version --client -o yaml \
    && rm -f /tmp/kubectl /tmp/kubectl.sha256

# jq (CVE-2026-32316 대응: 공식 정적 바이너리 사용)
# -------------------------------------------------------------
RUN curl -fsSL "https://github.com/jqlang/jq/releases/download/jq-${JQ_VERSION}/jq-linux-amd64" -o /tmp/jq-linux-amd64 \
    && curl -fsSL "https://github.com/jqlang/jq/releases/download/jq-${JQ_VERSION}/sha256sum.txt" -o /tmp/jq-sha256sum.txt \
    && (cd /tmp && awk '$2 == "jq-linux-amd64" { print; found=1 } END { if (!found) exit 1 }' jq-sha256sum.txt > jq.sha256 \
        && sha256sum -c jq.sha256) \
    && install -m 755 /tmp/jq-linux-amd64 /usr/local/bin/jq \
    && jq --version \
    && rm -f /tmp/jq-linux-amd64 /tmp/jq-sha256sum.txt /tmp/jq.sha256

# timezone setting
RUN ln -snf /usr/share/zoneinfo/Asia/Seoul /etc/localtime

# Copy files needed during both installation and runtime
# -------------
COPY xml/web_redis.xml $WORKING_DIR/
COPY xml/context-manager_redis.xml $WORKING_DIR/
COPY --chmod=775 shell/entrypoint.sh /entrypoint.sh
COPY --chmod=775 shell/pre-stop.sh /pre-stop.sh
COPY --chmod=775 shell/post-start.sh /post-start.sh
COPY --chmod=775 shell/install-jjobs.sh shell/after-install.sh $WORKING_DIR/
COPY --chmod=775 shell/install-agent.sh $WORKING_DIR/
COPY --chmod=775 shell/use-custom-jdk.sh $WORKING_DIR/
COPY --chmod=775 shell/start-all.sh shell/stop-all.sh $WORKING_DIR/
COPY --chmod=775 shell/sample-shell.sh $WORKING_DIR/
COPY --chmod=775 shell/agent-healthcheck.sh $WORKING_DIR/
COPY --chmod=775 shell/network-status-check.sh $WORKING_DIR/
COPY --chmod=775 shell/readiness.sh $WORKING_DIR/
COPY --chmod=775 shell/liveness.sh $WORKING_DIR/
COPY --chmod=775 shell/tail-agent-syslog.sh $WORKING_DIR/
COPY --chmod=775 installer/jjob_installer_linux_x64.sh /install/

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
