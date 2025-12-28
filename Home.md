# muTube
muTube is a YouTube player for muOS.  It lets you watch videos, download them for offline use, and control playback easily—all in a simple interface designed for handheld devices.
## Disclaimer
I built muTube using LOVE2D inside a WSL environment (Ubuntu). And this is actually my first time making a repo! So if you can suggest absolutley anything to me, that'd be great! 
## Features
* Watch YouTube on MuOS
* Built using Love2D
* Uses yt-dlp for stream links
* Uses custom mpv binary made by **escal8tor** that allows SDL2 for TrimUI Brick for playback
## Planned Features
* Download videos for offline viewing
* Optimizations
## Contributors and Helpers!
This project was made possible with help from the following people and communities:
* gabrielvfale -  Referenced **Scrappy** that influenced the app structure and architecture
* escal8tor - Provided aarch64 mpv binaries for TrimUI Brick
* The muOS Crew - Platform, tooling, and documentation that made this project possible
## Installation (beta)
There are no releases as of right now. Here are instructions on how you can (kinda) replicate my setup for testing. 
## Windows/Linux
* Linux Machine or Windows Subsystem for Linux
* Install dependencies `sudo apt install \
  love \
  mpv \
  yt-dlp \
  ffmpeg \
  git \
  nodejs
`
* Download Source Code 
* Download aarch64/arm64 binaries for nodejs (optional)
* Put nodejs aarch64/arm64 binaries and libraries inside /bin/ and /bin/libs.aarch64 (optional)
* Modify `dev_launch.sh` to use your system's libraries (instead of aarch64/arm64 version)
* Launch `dev_launch.sh`
## muOS
* Download Source Code
* Download aarch64/arm64 binaries for nodejs (optional)
* Put nodejs aarch64/arm64 binaries and libraries inside /bin/ and /bin/libs.aarch64 (optional)
* Copy`muTube` folder into `/mnt/mmc/MUOS/application`
* Launch **muTube **in Applications 

