# How to install YADMB on Debian based distro

First thing, we need to install some packages

```
sudo apt install build-essential golang-go git youtube-dl ffmpeg python3-pip libopus-dev -y
```

After installation is done, we can clone the repo with

```
git clone https://github.com/TheTipo01/YADMB
```

Enter the directory, and build the bot

```
cd YADMB
go build
```

We still need to install DCA and LyricsGenius

```
go get -u github.com/bwmarrin/dca/cmd/dca
sudo pip3 install lyricsgenius
```

Final things:
- add `dca` to your path, you can do that by creating a symlink of that executable to your `/usr/bin` directory (`ln -s /home/thetipo01/go/bin/dca /usr/bin/dca`)
- modify the `example_config.yml`, adding all required tokens and renaming it to `config.yml`