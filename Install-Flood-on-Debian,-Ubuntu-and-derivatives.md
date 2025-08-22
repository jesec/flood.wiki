## Install Flood on Debian, Ubuntu and derivatives

### APT

Architectures available: `amd64`, `arm64`. 

Add the flood-apt-repo.pages.dev repository

```sh
echo "deb [trusted=yes] https://flood-apt-repo.pages.dev/ devel main" | sudo tee /etc/apt/sources.list.d/flood.list
```
Note the above repository is [experimental](https://github.com/jesec/flood/issues/843#issuecomment-2622449442) and per the [Debian documentation](https://manpages.debian.org/unstable/apt/sources.list.5.en.html) [trusted=yes] should "only be used in a local and trusted context (if at all) as otherwise security is breached." You may prefer to download the deb from the [releases page](https://github.com/jesec/flood/releases) for manual installation instead.
***

Install `flood`

```sh
sudo apt update
sudo apt install -y flood

# install rTorrent (optional)
sudo apt install -y rtorrent
```

***

Flood has been installed. Run `flood` to start. See README for more details.

***

Add Flood as a service (optional)

```sh
# create a service user if you don't already have one
# sudo useradd -m -s /bin/false download

# e.g. sudo systemctl enable flood@download.service
sudo systemctl enable flood@<replace with service user>.service

# enable rTorrent service (if installed and used)
sudo systemctl enable rtorrent@<replace with service user>.service

# start services
sudo systemctl start flood@<replace with service user>.service
sudo systemctl start rtorrent@<replace with service user>.service
```

### npm

Install latest Node.js runtime. Flood tracks Current and provides support to Active LTS as well.

`curl -sL https://deb.nodesource.com/setup_current.x | sudo -E bash -`

`sudo apt install -y nodejs`

***

Check Node.js version.

`node -v`

***

Install Flood globally.

`sudo npm i -g flood`

***

Start Flood.

`flood`

It should return something like this:

`Flood server starting on http://127.0.0.1:3000.`

Quit Flood with <kbd>Ctrl</kbd>-<kbd>C</kbd>

`flood --help` gives hints about configuration options.

***

To keep Flood running in the background you can use systemd service ([check wiki](https://github.com/jesec/flood/wiki/Install-Flood-as-a-service-%28systemd%29)), `nohup`/`&`, `screen` or `tmux`:

`nohup flood &`

**screen**

`sudo apt install screen`

`screen -dmS flood`

`screen -r flood`

***

It's important to keep Flood secure. `--allowedpath` can be used to restrict file system operations to specified directories.

Flood only needs write access to the runtime directory and potential download directories.

Access to runtime directory is implied by `--rundir` (by default `~/.local/share/flood`). So specify `--allowedpath` for download directories.

`flood --allowedpath ~/rtorrent/download`

***

To configure Nginx, [check wiki](https://github.com/jesec/flood/wiki/Using-Flood-behind-a-web-server-(Nginx)).

***

Always check the [security section](https://github.com/jesec/flood/wiki/Security-precautions)!

