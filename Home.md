# Vítejte v našem deníku práce!
- Na dalších řádcích se můžete seznámit s postupem práce.

## 20.9. 
- Přeložení oficiálních stránek freifunk, včetně návodů na konfiguraci routerů.
      Download firmwaru na pozdější nahrání na routery.

## 27.9. 
- Seznámení s hardwarem, konkrétně s routrem TP LINK - WR1043ND a TP LINK WR941ND.
      
## 14.10. 
- Nahrání OpenWrt na router WR1043ND.

## 26.11.
- Založení virtuálního stroje a spojení přes SSH kubpat.

## 27.11.
- Přihlášení kubpat ssh root@192.168.22.113
       IP router 192.168.42.1 (TP LINK - WR1043ND)
       192.168.3.1 (TP LINK WR941ND)

## 3.11. 
- Zadání příkazů na stažení firmwaru: 
      1) apt-get install git subversion build-essential libncurses5-dev zlib1g-dev gawk \
      unzip libxml-perl flex wget gawk libncurses5-dev gettext quilt python libssl-dev

      2) git clone https://github.com/freifunk-berlin/firmware-builder.git
      cd firmware
      make

The build will take some time. You can improve the build time with build options such as -j <number of cores>. V=s will give more verbose error messages.

## 4.11. 
- Po zjištění nedostatku velikosti disku jsme museli disk zvětšit na 20GB.

Kompilace firmwaru přes SSH, nahrání z SSH zkompilovaný firmware na PC a následně  na     router TP LINK  WR941ND.

Nahrání firmwaru do routeru - pomocí příkazu scp jsme stáhli firmware z ssh serveru a nahráli na router. V prohližeči jsmme najeli na adresu 192.168.42.1 a nastavili potřebné jméno a heslo.
Stejný postup byl u obou boxů. U typu WR1043ND je větší pamět, konrkétně 8GB oproti 4GB u routru WR941ND. 

Zkompilované zařízením jsem vyrobili svůj vlastní imgage. Poté bylo potřeba doinstalovat opkg a openvpn. 

Nyní se postupně seznámíme s konfiguraci openvpn(přes jaký port komunikovat, s jakým serverem komunikovat)
(nákres na vyfocený namobilu
Tedka máme s tímto boxem udělané interfacy a lan.

Po zjištění nedostatku velikosti disku jsme museli disk zvětšit na 20GB.

Nutno udělat číslovací plán 

Přidání firmwaru - OpenWrt na modul NanoStation M2, s defaultní adresou 192.168.1.20

## 10.11.  
- Nastavení nových INTERFACU na oba dva routery (WR1043ND = 192.168.42.1) a (WR941ND = 192.168.44.1). Také jsme nastavili adresu sítě na 192.168.43.0.

- Na routeru WR1043ND jsme vytvořili novou wifi sít mesh pomocí OLSR(192.168.43.0).

- Připojili jsme se k wifi routerem WR941ND a nastavili potřebné konfigurace. Routery mezi sebou kominukují, 
ale na routru (WR941ND) dělá problém firewall.

V dalším kroku musíme vyřešit problém s firewallem.

## 11.11. 
Zjistili jsme, že problém není ve firewall. Problém byl v routovacích tabulkách. Museli jsme vytvořit novou routovací tabulku. Máme dvě(může být i několik) tabulky první je hlavní(main) tabulka a druhá tabulka OLSR.

příkazy: 1) ip rule add from 192.168.44.160/024 table olsr
        
         2) ip rule add to 192.168.44.0/24 table olsr

1) ip rule flush

      a)mesh lan 10.0.2.0/24
      b)192.168.42.1 (lan) 
      c)pak mash 10.0.0.0/30
      d)pak lan 192.168.44.0/24
      e) mesh lan 10.0.0.1.0/24


## 18.11. 
- nastavení adresních prostoru na porty eth0.3 
- nastavení portu 3 (dhcp, mash)
- nastavení bridge
- nastavení firewallových providel mesh je za nat atd
- dva prostory na veřejné ip adresy

## 25.11. 
- Vytvoření nové wifi na routeru 192.168.42.1
- Acces Point - centralizovaný, druhá a třetí strana se nevidí.
- Ad-Hoc - bezpečnější, druhá a třetí strana můžou kominukovat přímo spolu a vidí se.

- Přidání zařízení  Mikrotik Routeboard, ze kterého musíme vytvořit Koncentrátor.
(http://routerboard.com/RB2011UiAS-2HnD-IN)
OpenVpc na mikrotiku
nastavení veřejné adresy 192.168.45.1/25 na ether2

wiki.mikrotik.com/wiki/OpenVPN_Configuration_Step_by_Step

V době kdy už máme s projektem finišovat se objevil zavazný problém
při generaci certifikatu nejde vložit jméno templatu po příkazu
 create-certificate-request je vyskočí template: a nejde nic zadat
o pokus přidání ceritfikatu add template nejde zadat nic

Přihlašení na sense, vytvoření virtuálního stroje.
Vygenerování certifikátu a nashlédné nahrání do routeru.

https://github.com/freifunk-berlin/ca.berlin.freifunk.net



## Vypracovali: Jakub Smija a Patrik Málik.

