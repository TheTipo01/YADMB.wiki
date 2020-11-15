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

Remember to modify the `example_config.yml`, adding all required tokens and renaming it to `config.yml`