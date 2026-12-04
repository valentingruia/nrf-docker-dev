# Updated docker container for Nordic Semiconductor

> [!NOTE]
> I wanted a container where I could do development work as a regular user. However, I found that **nrfutil** was designed to run as *root*, so using it as another user requires ongoing workarounds.
> **nrfutil** downloads tools to the path set by the `NRFUTIL_HOME` environment variable, and:
> - The tools are installed with `_rwxr-xr-x_` permissions, so other users in the same group cannot modify or manage them properly.
> - Other installed apps need to write to the same `NRFUTIL_HOME` directory and must be run as `root`.
>
> :warning: The initial implementation is saved in 'Dockerfile_unused'

The container is used with root privilege. The nordic tooling is done from `nRF Connect for VS Code` from `vscode` IDE.
