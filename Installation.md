# Installation (beta)
There are no releases as of right now. Here are instructions on how you can (kinda) replicate my setup for testing. 
# Windows/Linux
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
# muOS
* Download Source Code
* Download aarch64/arm64 binaries for nodejs (optional)
* Put nodejs aarch64/arm64 binaries and libraries inside /bin/ and /bin/libs.aarch64 (optional)
* Copy`muTube` folder into `/mnt/mmc/MUOS/application`
* Launch **muTube **in Applications 
