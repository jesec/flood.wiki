## Installing Flood on Debian/Ubuntu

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

Quit Flood with `ctrl+c`
***

To keep Flood running in the background you can use Systemd ([check wiki](https://github.com/jesec/flood/wiki/Install-Flood-as-a-service-%28systemd%29)) or screen (or tmux, or...):

`sudo apt install screen`

`screen -dmS flood`

`screen -r flood`

It's important to keep Flood secure, so we will use it's internal security features to harden it up.

We will only allow write access to Floods runtime directory and the download directory of our torrent client (rtorrent in this case).
We also set the baseuri to "/flood" to serve Flood behind Nginx like this: `yourdomain.tld/flood/`

`flood --allowedpath ~/.local/share/flood --allowedpath ~/rtorrent/download --baseuri=/flood`
***
To configure Nginx [check wiki](https://github.com/jesec/flood/wiki/Using-Flood-behind-a-web-server-(Nginx)).
***
Always check the [security section](https://github.com/jesec/flood/wiki/Security-precautions)!

