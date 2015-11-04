Welcome to the firmware-packages-master wiki!

Přihlášení kubpat ssh root@192.168.22.113
IP router 192.168.42.1
          192.168.3.1

Příkazy: 
1) apt-get install git subversion build-essential libncurses5-dev zlib1g-dev gawk \
  unzip libxml-perl flex wget gawk libncurses5-dev gettext quilt python libssl-dev

2)  git clone https://github.com/freifunk-berlin/firmware-builder.git
cd firmware
make

The build will take some time. You can improve the build time with build options such as -j <number of cores>. V=s will give more verbose error messages.

Kompilace firmwaru přes SSH, nahrání z SSH zkompilovaný firmware na PC a následně na router TP LINK  
WR941ND.

4.11. Po zjištění nedostatku velikosti disku jsme museli disk zvětšit na 20GB.
