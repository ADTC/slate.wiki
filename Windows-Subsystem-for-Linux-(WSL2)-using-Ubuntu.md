# How to set up Slate in WSL

This setup uses Ubuntu 20.04.4 LTS running on WSL2 (Windows Subsystem for Linux version 2).

I believe it could also be used for a standalone installation of Ubuntu, though your mileage may vary.

## MKCert

1. `curl -JLO "https://dl.filippo.io/mkcert/latest?for=linux/amd64"`
1. `chmod +x mkcert-v*-linux-amd64`
1. `sudo cp mkcert-v*-linux-amd64 /usr/local/bin/mkcert`
1. `rm mkcert-v*-linux-amd64`
1. `cd ~/.localhost_ssl`
1. `mkcert -install`
1. `mkcert localhost 127.0.0.1 $(ipconfig | where {$_ -match 'IPv4.+\s(\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})' } | out-null; $Matches[1])`
1. `mv localhost+*-key.pem server.key`
1. `mv localhost+*.pem server.crt`

## Slate installation

1. `sudo apt update && sudo apt -y upgrade`
1. `sudo apt install -y build-essential libssl-dev libpng-dev`
1. `curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash`
1. `exit`
1. `nvm install node --lts`
1. `curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -`
1. `echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list`
1. `sudo apt update && sudo apt install -y --no-install-recommends yarn`
1. `sudo apt autoremove` _(optional; just to clean up any unnecessary installations)_
1. `source ~/.profile`
1. Edit `~/.slaterc` and change `"tracking"` to `false` otherwise your project will fail with 404 errors from the _deprecated_ analytics tracking mechanism.
   * If you can't find this file or the parameter, you may need to do this step later, after setting up the project and running any of the `yarn` commands.

## Slate project

1. Clone your Slate project's Git repository and `cd` to the project root.
1. `CXXFLAGS="--std=c++17" yarn install`
1. Edit `node_modules/ip/lib/ip.js` to change line 385 from `details.family = details.family.toLowerCase();` to `details.family = details.family.toString().toLowerCase();`
1. In project root, create a `.env` file _(no name, just `.env`)_ and populate it [according to Slate docs](https://shopify.github.io/slate/docs/connect-to-your-store).
   * Insert `SLATE_IGNORE_FILES=config/settings_data.json` to exclude this file.
   * Insert `SLATE_USER_EMAIL=<your email address>` to avoid the prompt for email address.
1. Edit `slate.config.js` to add `'network.externalTesting': false,` under `module.exports`
1. `yarn start` or `yarn watch` or `yarn build` or `yarn deploy` etc.
1. If the assets are failing to load, open a new browser tab and visit `https://localhost:3001` and bypass the certificate failure. Then refresh the preview on `https://localhost:3000` to see it properly with all the assets.

## Optional steps

This may not be necessary, since we're using `yarn`. These steps were done trying to fix `npm install` but perhaps `yarn install` will not have the same errors. Only try these if you're getting Python-related or SSL-related errors upon doing `yarn install`:

1. `sudo apt install python2`
1. Add this to your `~/.bashrc` file `export NODE_OPTIONS=--openssl-legacy-provider`
   * Also execute (in current session): `export NODE_OPTIONS=--openssl-legacy-provider` (or source the `.bashrc` file or open a new session).

![That's all Folks!](https://user-images.githubusercontent.com/6047296/165949997-b4b4a871-bf96-4189-bb6c-8a96b3242eb1.jpg)