+ [Install **nodejs** and **npm**:](https://nodejs.org/en/download/package-manager)

> ArchLinux:
> ```
> sudo pacman -Syy
> sudo pacman -S nodejs npm
> ```
>
> Debian and Ubuntu based distributions:
> ```
> curl -sL https://deb.nodesource.com/setup_current.x | sudo -E bash -
> sudo apt-get install -y nodejs
> ```

+ Create a user for Flood:

> This is for security. Check [Security](https://github.com/jesec/flood/wiki/Security-precautions) section for more details.
> You may skip this section if you already have an unprivileged user.

```
sudo useradd --create-home --shell /bin/false flood
```

+ Install Flood:

```
sudo npm i -g flood
```

+ Check Flood's parameters:

```
flood --help
```

+ Create the file `/etc/systemd/system/flood.service`:
> This guide assumes `User=flood`.

> You can append parameters to `ExecStart=/usr/bin/flood`.

```
[Unit]
Description=Flood Web UI
After=network.target

[Service]
WorkingDirectory=~
ExecStart=/usr/bin/flood
User=flood

[Install]
WantedBy=multi-user.target
```

+ Enable Flood service (run at boot)

```
sudo systemctl enable flood.service
```

+ Start Flood:

```
sudo systemctl start flood.service
```