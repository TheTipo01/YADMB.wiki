# How to install YADMB on Debian based distro

First thing, we need to install some packages

```Bash
sudo apt install build-essential golang-go git yt-dlp ffmpeg libopus-dev -y
```

After installation is done, we can clone the repo with

```Bash
git clone https://github.com/TheTipo01/YADMB
```

Enter the directory, and build the bot

```Bash
cd YADMB
go build
```

We only need to install DCA

```Bash
go get -u github.com/bwmarrin/dca/cmd/dca
```

Final things:
- add `dca` to your path, you can do that by creating a symlink of that executable to your `/usr/bin` directory (`ln -s /home/thetipo01/go/bin/dca /usr/bin/dca`)
- modify the `example_config.yml`, adding all required tokens and renaming it to `config.yml`
- for info about creating and adding the bot, see the following [page](https://github.com/TheTipo01/YADMB/wiki/Creating-and-adding-the-bot-to-your-server)