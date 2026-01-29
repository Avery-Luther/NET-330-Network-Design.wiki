The Kali boot sticks that are provided for this lab are from the stone ages (2-3 years ago). There are a few issues with running a boot stick that old, particularly those surrounding the apt package manager. To fix those issues run the following commands:
```
# Setting the time to sync to NTP
sudo timedatectl set-ntp true
# Fixing the public key issue caused by a lost private key
sudo wget https://archive.kali.org/archive-keyring.gpg -O /usr/share/keyrings/kali-archive-keyring.gpg
```