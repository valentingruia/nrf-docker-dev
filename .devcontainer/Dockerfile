FROM ubuntu:24.04 as base
ARG DEBIAN_FRONTEND=noninteractive

ARG NCS_VERSION=v3.4.0          # pick the NCS version you want
ARG HOST_ARCH=amd64


WORKDIR /workdir

# gcc-multilib make = Host tools for native_sim build
# python 3.8 is installed by toolchain manager hence older version of libffi is required
# SCM (Source Code Management) tolls
RUN apt-get -y update \
    && apt-get -y upgrade \
    && apt-get -y install --no-install-recommends \
    sudo vim nano wget unzip \
    openssh-client openssh-server\
    git git-lfs clang-format gcc-multilib make libunistring-dev \
    udev usbutils libusb-1.0-0 python3 python3-pip \
    && apt-get -y clean \
    && rm -rf /var/lib/apt/lists/*

# delete the root password
# configure ssh server to accept empty password
RUN passwd -d root \
    && mkdir -p /run/sshd \
    && chmod 0755 /run/sshd \
    && sed -i \
        -e 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' \
        -e 's/^#\?PermitEmptyPasswords.*/PermitEmptyPasswords yes/' \
        -e '/^PermitEmptyPasswords yes/a PermitRootLogin yes' \
        /etc/ssh/sshd_config


# Set path where nrfutil stores command packages, configurations and data
ENV NRFUTIL_HOME=/opt/nrfutil
RUN mkdir -p ${NRFUTIL_HOME} \
    && chmod -R a+rwX ${NRFUTIL_HOME}

# Install nrfutil
RUN HOST_ARCH_LABEL=$([ "${HOST_ARCH}" = "amd64" ] && echo "x86_64" || echo "aarch64") \
    && wget -q -O /usr/local/bin/nrfutil "https://files.nordicsemi.com/artifactory/swtools/external/nrfutil/executables/${HOST_ARCH_LABEL}-unknown-linux-gnu/nrfutil" \
    && chmod +x /usr/local/bin/nrfutil

# ClangFormat configuration file from the nRF Connect SDK.
RUN wget -q -O .clang-format https://github.com/nrfconnect/sdk-nrf/blob/main/.clang-format


# Force UTF-8 locale so tmux renders Unicode block characters correctly.
RUN echo 'export LANG=C.UTF-8' >> /home/.bashrc

# Overwrite dash
RUN rm /bin/sh && ln -s /bin/bash /bin/sh

# Copy needed files to image
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

# is overwritten by the vscode with its own loop.
# ssh server listening port & start the service
EXPOSE 22
#CMD ["/usr/sbin/sshd", "-D", "-e"]

# entrypoint is overwritten by the vscode with its own loop.
ENTRYPOINT ["/bin/bash", "entrypoint.sh"]

