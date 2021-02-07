## Installing Flood on Debian, Ubuntu and derivatives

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

Quit Flood with `Ctrl-C`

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

