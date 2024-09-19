# Windows & Mac OS
[https://github.com/orangex/LazzyMusic-Server/releases/latest](https://github.com/orangex/LazzyMusic-Server/releases/latest)
# Docker
> In this way, only the Linux_x64(amd64) host or Linux_arm64 host is supported!  
> 通过 Docker 部署时，只支持 x64 Linux 或 arm64 Linux 的宿主设备。

## Using docker command line tool:

` docker run -d \
   --name lazzymusic \
   --restart=unless-stopped \
   -v  /Users/dash/Music/LazzyMusicData:/music \
   -v  /Users/dash/Music/LazzyMusicLibrary:/data \
   --network host\
   nu11pointer/lazzymusic:latest
`