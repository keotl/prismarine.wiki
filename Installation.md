# Ubuntu
## Dependencies:
`ffmpeg python3-pip python3.6 nginx`
## Using the provided .deb file (recommended)
Download the latest .deb package from the [releases page](https://github.com/keotl/prismarine/releases). 

`sudo dpkg -i prismarine.deb`

`sudo apt install -f`

Edit `/usr/lib/prismarine-server/application.yml` to configure the audio file path.

## Manual installation
### Create a prismarine user
`useradd prismarine`
### Clone the project
`git clone https://github.com/keotl/prismarine /usr/lib/prismarine-server`
### 