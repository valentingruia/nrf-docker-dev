# Updated docker container for Nordic Semiconductor

This is an updated Docker container designed to encapsulate the Nordic Semiconductor development environment. I started with an updated version of [nrf-docker](https://github.com/NordicPlayground/nrf-docker), but then discovered that the latest approach is to use the VS Code extensions developed by Nordic Semiconductor. Under the hood, these extensions deploy and use _nrfutil_ in a managed environment. nrfutils is then used to install nRF Connect SDK (NCS), toolchains, devices.

``` bash
root@8993c200916c:/workdir/project# which nrfutil
/root/ncs/toolchains/197d1ad490/nrfutil/bin/nrfutil

root@8993c200916c:/workdir/project# $NRFUTIL_HOME
bash: /root/ncs/toolchains/197d1ad490/nrfutil/home
```
Documentation for packets:
- [nrfutil](https://docs.nordicsemi.com/r/bundle/nrfutil/page/get-started)
- [nRF Connect SDK](https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/installation.html)



> [!NOTE]
> I wanted a container where I could do development work as a regular user. However, I found that **nrfutil** was designed to run as *root*, so using it as another user requires ongoing workarounds.
> **nrfutil** downloads tools to the path set by the `NRFUTIL_HOME` environment variable, and:
> - The tools are installed with `rwxr-xr-x` permissions, so other users in the same group cannot modify or manage them properly.
> - Other installed apps need to write to the same `NRFUTIL_HOME` directory and must be run as `root`.
>
> :warning: The initial implementation [ends at this commit](https://github.com/valentingruia/nrf-docker-dev/tree/0bf5fe97bbcfc04d3e5b6784a61ef20783bf2b69).

The container is used with root privilege. The nordic tooling is done from `nRF Connect for VS Code` from `vscode` IDE.
