## Installation

### Windows
Open a Powershell window, execute the following command:
```
iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/d8ahazard/glimmr/dev/script/setup_win.ps1'))
```


### Raspberry Pi
Execute the following command:
```
bash <(curl -s https://raw.githubusercontent.com/d8ahazard/glimmr/dev/setup_pi.sh)
```

*Alternatively*, you can flash a custom image directly to your pi from here:

https://mega.nz/folder/brR31IKS#B7EI5KTr24ZwXdpdeG6pTw 

You will need to use "BalenaEtcher", a free software for flashing the image.

https://www.balena.io/etcher/

Once Balena is installed and loaded, select the image file you downloaded from above, and make sure your 
micro SD card is connected to your computer. Select the SD card, and click "Flash" to begin.

Once the image is flashed, there are two more things you want to do.

The computer should have recognized the boot partition of the SD card and loaded it, most likely as 
drive D:. Find and open this folder.

Once opened, create two files.

The first is just an empty text file called "ssh". This is not required, but when created, will
enable you to remotely connect to your pi via Putty or other SSH client. If you don't know what this
means or have no use for it, skip this.

Secondly, create a file called "wpa_supplicant.conf". This is the configuration for your wireless network, 
and is probably something you'll want to do.

Open this file in notepad++ or another text editor, and paste the below text:

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=<Insert 2 letter ISO 3166-1 country code here>

network={
 ssid="<Name of your wireless LAN>"
 psk="<Password for your wireless LAN>"
}
```

Once pasted, edit the file accordingly. Replace <Inset 2 letter ISO...> with US, UK, whatever your country code is.

Replace <Name of your wireless LAN> with your network name, keeping the quotes.
Replace <Password for your wireless LAN> with your network password, again, keeping the quotes.

Save the file, and you're ready to go! Insert the SD card in your pi, power it on, and enjoy!


### Linux
Execute the following command:
```
sudo su
bash <(curl -s https://raw.githubusercontent.com/d8ahazard/glimmr/dev/setup_linux.sh)
```
You may want to reboot your computer after exectution if it's a first-time install...


### docker
Use the following command. You don't need to specify the ASPNETCORE_URLS value, unless you wish to change the default
port that the web UI listens on. If so, modify the port number. e.g.: 'http://+:5699' to 'http://+:80'

```
docker create \
  --name=glimmr \
  -v <path to data>:/etc/glimmr \
  -p 1900:1900/udp \
  -p 2100:2100/udp \
  -p 5353:5353/udp \  
  -p 8888:8888/udp \ 
  -p 56700:56700/udp \ 
  -p 60222:60222/udp \ 
  -p 80:5699 \
  -p 443:5670 \
  --network="bridge" \
  --restart unless-stopped \
  digitalhigh/glimmr
```


### docker-compose

Compatible with docker-compose v2 schemas.

```
---
version: "2"
services:
  glimmr:
    image: d8ahazard/glimmr
    container_name: glimmr
    restart: unless-stopped
    network: bridge
	volumes:
      	- <path to data>:/etc/glimmr
    ports:
      	- 1900:1900/udp
  	- 2100:2100/udp
  	- 5353:5353/udp
  	- 8888:8888/udp
  	- 56700:56700/udp
  	- 60222:60222/udp
  	- 5699:5699
```

## Parameters

Container images are configured using parameters passed at runtime (such as those above). These parameters are separated by a colon and indicate `<external>:<internal>` respectively. For example, `-p 8080:80` would expose port `80` from inside the container to be accessible from the host's IP on port `8080` outside the container.

| Parameter | Function |
| :----: | --- |
| `-v <path_to_data>/etc/glimmr` | Change <path_to_data> to the location where to keep glimmr ini |
| `-p 1900:1900\udp` | Hue Discovery port |
| `-p 2100:2100\udp` | Hue Broadcast port |
| `-p 5353:5353\udp` | MDNS Discovery port |
| `-p 8888:8888\udp` | DS Emulation port |
| `-p 56700:56700\udp` | LIFX Discovery port |
| `-p 60222:5353\udp` | Nanoleaf Discovery port |
| `-p 5699:5699` | Web UI port |
| `-network="bridge"` | Because Glimmr requires MDNS for discovery, it is recommended to use a bridge when running this container, otherwise a binding error on port 5353 is likely to occur. |
