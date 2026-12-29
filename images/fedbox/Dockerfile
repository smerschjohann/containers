FROM docker.io/library/fedora:44@sha256:15da97ed9aa94dd3d92c3925eb89520f6c80e07ea7ee24cba848d1f8b6912b3e as fedbox
ARG TARGETARCH

RUN dnf remove -y shadow-utils && dnf install -y \
        procps-ng moreutils btop git wget rg \
        jq vim quilt fzf zsh age gdu eza \
        python python3-pip \
        zstd zip p7zip p7zip-plugins \
        bash-completion tmux \
        just nodejs sqlite3 \
        podman podman-compose podman-docker buildah catatonit \
        libicu make zig \
        shadow-utils mkfs.ext4 bubblewrap socat iproute lsof && \
    dnf clean all && rm -rf /var/cache/yum

COPY --chown=0:0 system_files /

ENV HELM_PLUGINS=/opt/helm-plugins

ENV PATH="/usr/local/go/bin:${PATH}"

# renovate: datasource=github-releases depName=helm/helm
ARG HELM_VERSION=v4.3.3

# renovate: datasource=github-releases depName=helmfile/helmfile
ARG HELMFILE_VERSION=v1.10.0

# renovate: datasource=github-releases depName=helmfile/vals
ARG VALS_VERSION=v0.54.0

# Install Go from official tarball instead of distro package
ARG GO_VERSION=1.27.0

# renovate: datasource=github-releases depName=kubernetes/kubernetes
ARG KUBERNETES_VERSION=v1.38.0

# renovate: datasource=github-releases depName=gokcehan/lf
ARG LF_VERSION=r41

ARG CRANE_VERSION=v0.21.3

RUN set -ex -o pipefail && curl -Lo /usr/local/bin/kubectl "https://dl.k8s.io/release/${KUBERNETES_VERSION}/bin/linux/${TARGETARCH}/kubectl" && \
    curl -sL "https://get.helm.sh/helm-${HELM_VERSION}-linux-${TARGETARCH}.tar.gz" | tar zxvf - -C /usr/local/bin --strip-components=1 && \
    curl -sL "https://github.com/helmfile/helmfile/releases/download/${HELMFILE_VERSION}/helmfile_${HELMFILE_VERSION#v}_linux_${TARGETARCH}.tar.gz" | tar zxvf - -C /usr/local/bin && \
    curl -sL "https://github.com/helmfile/vals/releases/download/${VALS_VERSION}/vals_${VALS_VERSION#v}_linux_${TARGETARCH}.tar.gz" | tar zxvf - -C /usr/local/bin && \
    curl -sL "https://github.com/gokcehan/lf/releases/download/${LF_VERSION}/lf-linux-${TARGETARCH}.tar.gz" | tar zxvf - -C /usr/local/bin && \
    curl -sL "https://github.com/google/go-containerregistry/releases/download/${CRANE_VERSION}/go-containerregistry_Linux_${TARGETARCH/amd64/x86_64}.tar.gz" | tar zxvf - -C /usr/local/bin && \
    mkdir -p /opt/helm-plugins && \
    curl -sL "https://github.com/databus23/helm-diff/releases/download/v3.15.0/helm-diff-linux-${TARGETARCH}.tgz" | tar zxvf - -C /opt/helm-plugins && \
    rm -f /usr/local/bin/LICENSE /usr/local/bin/README* && chmod a+x /usr/local/bin/* && \
    TMPDIR=$(mktemp -d) && \
    cd $TMPDIR; curl -sL "https://github.com/kubernetes-sigs/krew/releases/latest/download/krew-linux_${TARGETARCH}.tar.gz" | tar zxvf - && HOME=/etc/skel ./krew-linux_${TARGETARCH} install krew ctx ns && \
    rm -rf $TMPDIR

RUN curl -sSL "https://go.dev/dl/go${GO_VERSION}.linux-${TARGETARCH}.tar.gz" -o /tmp/go${GO_VERSION}.linux-${TARGETARCH}.tar.gz && \
    rm -rf /usr/local/go && \
    tar -C /usr/local -xzf /tmp/go${GO_VERSION}.linux-${TARGETARCH}.tar.gz && \
    rm -f /tmp/go${GO_VERSION}.linux-${TARGETARCH}.tar.gz && \
    chmod -R 0755 /usr/local/go/bin && \
    ln -sf /usr/local/go/bin/go /usr/local/bin/go

RUN useradd -s /usr/bin/zsh -G wheel -pcoder coder && \
    echo "coder ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers.d/nopasswd && \
    chmod 0400 /etc/shadow && \
    chmod 700 /etc/skel/.ssh

# Pre-clone zsh plugins at build time so the first shell starts instantly and
# works without network access (loaded in place from $ZPLUGINDIR_SYSTEM;
# plugin-load clones additional plugins into the persistent home dir)
ENV ZPLUGINDIR_SYSTEM=/usr/share/zsh/plugins
RUN set -ex && \
    mkdir -p "$ZPLUGINDIR_SYSTEM" && \
    for repo in \
        romkatv/powerlevel10k \
        ohmyzsh/ohmyzsh \
        reegnz/jq-zsh-plugin \
        Tarrasch/zsh-bd \
        zsh-users/zsh-autosuggestions \
        zsh-users/zsh-history-substring-search \
        zsh-users/zsh-syntax-highlighting; do \
        git clone -q --depth 1 --recursive --shallow-submodules "https://github.com/$repo" "$ZPLUGINDIR_SYSTEM/${repo##*/}" && \
        chown -R coder:coder "$ZPLUGINDIR_SYSTEM/${repo##*/}"; \
    done

VOLUME [ "/home/coder" ]
ENV HOME=/home/coder
# PID 1: reappt Zombies (Hook-/sshd-/Terminal-Kinder) und leitet Signale weiter;
# der Wrapper synchronisiert vorher /etc/skel nach $HOME
ENTRYPOINT [ "/usr/local/bin/entrypoint" ]
CMD [ "/usr/bin/zsh" ]

USER coder

FROM fedbox as fedbox-vscode
ARG TARGETARCH

# renovate: datasource=github-releases depName=microsoft/vscode
ARG VSCODE_VERSION=1.151.1

USER root

RUN set -eux; \
    case "${TARGETARCH}" in \
        amd64|x86_64) VS_CODE_OS=cli-alpine-x64 ;; \
        arm64|aarch64) VS_CODE_OS=cli-alpine-arm64 ;; \
        *) echo "Unsupported TARGETARCH=${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    VS_CODE_URL="https://code.visualstudio.com/sha/download?build=stable&os=${VS_CODE_OS}"; \
    curl -sL "$VS_CODE_URL" | tar zxvf - -C /usr/local/bin;

USER coder


FROM fedbox as fedbox-codeserver

ARG TARGETARCH

# renovate: datasource=github-releases depName=coder/code-server
ARG CODE_SERVER_VERSION=v4.151.0

USER root
RUN curl -LO https://github.com/coder/code-server/releases/download/${CODE_SERVER_VERSION}/code-server-${CODE_SERVER_VERSION#v}-${TARGETARCH}.rpm && \
    dnf install -y code-server*.rpm && rm code-server*.rpm && \
    dnf install -y openssh-server gcc && \
    dnf clean all && \
  	rm -rf /var/cache/yum
RUN chmod a+x /usr/bin/*

# OSC 52 clipboard fix (workbench.js) - applied at build time so code-server
# copies to the browser/system clipboard instead of the in-memory one
COPY --chown=0:0 code-server-osc52-patch /tmp/code-server-osc52-patch
RUN chmod a+x /tmp/code-server-osc52-patch && \
    /tmp/code-server-osc52-patch --quiet && \
    /tmp/code-server-osc52-patch --quiet --check && \
    rm -f /tmp/code-server-osc52-patch \
          /usr/lib/code-server/lib/vscode/out/vs/code/browser/workbench/workbench.js.orig-osc52

USER coder
EXPOSE 8080/tcp

ENTRYPOINT [ "/usr/local/bin/entrypoint", "--", "/usr/bin/code-server" ]
CMD [ "--bind-addr", "0.0.0.0:8080" ]

