Build instructions

```shell
sudo apt update && sudo apt install g++ xorg-dev xfonts-base libmotif-dev libfreetype6-dev libcurlpp-dev libcurl4-gnutls-dev make cmake git xwit tzdata -y && 
sudo useradd viewtouch ; 
sudo usermod -aG sudo viewtouch ; 
sudo mkdir /usr/viewtouch ; 
cd /usr/viewtouch &&
sudo mkdir src bin data ;
sudo chown -R viewtouch:viewtouch /usr/viewtouch && 
sudo chmod -R o+rw /usr/viewtouch &&
sudo passwd viewtouch
```

download fonts from http://viewtouch.com/vt_fonts/ into /usr/viewtouch/fonts
```shell
xset +fp /usr/viewtouch/fonts/ &
xset fp rehash &
```