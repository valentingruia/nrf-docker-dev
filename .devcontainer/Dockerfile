FROM ubuntu:24.04 as base
ARG DEBIAN_FRONTEND=noninteractive

ARG NCS_VERSION=v3.4.0          # pick the NCS version you want
ARG HOST_ARCH=amd64

# Passed from devcontainer.json (build.args)
ARG USERNAME
ARG GROUPNAME
ARG UID=1000
ARG GID=1000

WORKDIR /workdir

# gcc-multilib make = Host tools for native_sim build
# python 3.8 is installed by toolchain manager hence older version of libffi is required
# SCM (Source Code Management) tolls
RUN apt-get -y update \
    && apt-get -y upgrade \
    && apt-get -y install --no-install-recommends \
    sudo vim nano wget unzip openssh-client \
    git git-lfs clang-format gcc-multilib make libunistring-dev \
    udev usbutils libusb-1.0-0 python3 python3-pip \
    && apt-get -y clean \
    && rm -rf /var/lib/apt/lists/*


# Create or replace a user with the same UID/GID as the host user
RUN set -eux; \
    # Group
    if getent group "${GID}" > /dev/null; then \
      EXISTING_GROUP="$(getent group ${GID} | cut -d: -f1)"; \
      [ "${EXISTING_GROUP}" != "${USERNAME}" ] \
      && groupmod -n "${USERNAME}" "${EXISTING_GROUP}" || true; \
    else \
      groupadd -g "${GID}" "${USERNAME}"; \
    fi; \
    # User
    if getent passwd "${UID}" > /dev/null; then \
      EXISTING_USER="$(getent passwd ${UID} | cut -d: -f1)"; \
      if [ "${EXISTING_USER}" != "${USERNAME}" ]; then \
        usermod -l "${USERNAME}" -d "/home/${USERNAME}" -m -g "${GID}" "${EXISTING_USER}"; \
        passwd -d ${USERNAME}; \
      fi; \
    else \
      useradd -m -u "${UID}" -g "${GID}" -s /bin/bash "${USERNAME}"; \
    fi


# Add USERNAME to sudoers group and allow passwordless sudo
RUN echo "${USERNAME} ALL=(root) NOPASSWD:ALL" > /etc/sudoers.d/${USERNAME} \
    && chmod 0440 /etc/sudoers.d/${USERNAME} \
    && mkdir -p /home/${USERNAME}/.ssh \
    && chown -R ${USERNAME}:${GID} /home/${USERNAME}/.ssh \
    && chmod 700 /home/${USERNAME}/.ssh

# The plugdev group is required for nrfutil to access the USB device.
# The dialout group is required for serial port access.
RUN (getent group plugdev >/dev/null || groupadd plugdev) \
    && (getent group dialout >/dev/null || groupadd dialout) \
    && usermod -aG plugdev,dialout ${USERNAME}



# Set path where nrfutil stores command packages, configurations and data
ENV NRFUTIL_HOME=/opt/nrfutil
RUN mkdir -p ${NRFUTIL_HOME} \
    && groupadd -f nrfdev \
    && usermod -aG nrfdev ${USERNAME} \
    && chgrp -R nrfdev ${NRFUTIL_HOME} \
    && chmod -R g+rwX ${NRFUTIL_HOME} \
    && chmod g+s ${NRFUTIL_HOME}


# Install nrfutil
RUN HOST_ARCH_LABEL=$([ "${HOST_ARCH}" = "amd64" ] && echo "x86_64" || echo "aarch64") && \
    wget -q -O /usr/local/bin/nrfutil "https://files.nordicsemi.com/artifactory/swtools/external/nrfutil/executables/${HOST_ARCH_LABEL}-unknown-linux-gnu/nrfutil" && \
    chmod +x /usr/local/bin/nrfutil

# install the SDK as working user
#USER ${USERNAME}

# nrfutil commands
RUN nrfutil install device sdk-manager

# [NOTE] 'nrfutils sdk-manager' could be run after the docker build is run,
# or the image creation takes as long as 18 minutes.

# TODO: to be uncommented
# SDK + toolchain (takes several minutes, large image)
#RUN nrfutil sdk-manager install ${NCS_VERSION}

# ClangFormat configuration file from the nRF Connect SDK.
RUN wget -q -O .clang-format https://github.com/nrfconnect/sdk-nrf/blob/main/.clang-format

# SEGGER J-Link: download the .deb for your arch from segger.com
# (their download requires accepting a license, so copy it into the build context)
#COPY JLink_Linux_x86_64.deb /tmp/
#RUN apt-get update && apt-get install -y /tmp/JLink_Linux_x86_64.deb \
#    && rm -f /tmp/JLink_Linux_x86_64.deb && rm -rf /var/lib/apt/lists/*


# Force UTF-8 locale so tmux renders Unicode block characters correctly.
RUN echo 'export LANG=C.UTF-8' >> /home/$USERNAME/.bashrc

# switch back to root
#USER root

# Overwrite dash
RUN rm /bin/sh && ln -s /bin/bash /bin/sh

# Copy needed files to image
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

# entrypoint is overwritten by the vscode with its own loop.
ENTRYPOINT ["/bin/bash", "entrypoint.sh"]

