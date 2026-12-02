FROM nordicplayground/nrfconnect-sdk:v2.9-branch

# Passed from devcontainer.json (build.args)
ARG USERNAME
ARG UID=1000
ARG GID=1000

# create $USERNAME user with (UID 1000 preserved)
RUN test -n "$USERNAME" || (echo "USERNAME build arg is required" && exit 1) \
    && groupadd --gid $GID $USERNAME \
    && useradd --uid $UID --gid $GID -m -s /bin/bash $USERNAME \
    && apt-get update \
    && apt-get install -y --no-install-recommends sudo \
    && rm -rf /var/lib/apt/lists/* \
    && echo "$USERNAME ALL=(root) NOPASSWD:ALL" > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME \
    && (getent group plugdev >/dev/null || groupadd plugdev) \
    && (getent group dialout >/dev/null || groupadd dialout) \
    && usermod -aG plugdev,dialout $USERNAME \
    && mkdir -p /home/$USERNAME/.ssh \
    && chown -R $USERNAME:$GID /home/$USERNAME/.ssh \
    && chmod 700 /home/$USERNAME/.ssh


# Force UTF-8 locale so tmux renders Unicode block glyphs (claude's splash logo)
# correctly. Must also come before the tmux guard.
RUN echo 'export LANG=C.UTF-8' >> /home/$USERNAME/.bashrc

