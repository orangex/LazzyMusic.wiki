# Windows & Mac OS

# Docker

## Using docker command line tool:

` docker run -d \
   --name lazzymusic \
   --restart=unless-stopped \
   -v  /Users/dash/Music/LazzyMusicData:/music \
   -v  /Users/dash/Music/LazzyMusicLibrary:/data \
   --network host\
   nu11pointer/lazzymusic:latest
`