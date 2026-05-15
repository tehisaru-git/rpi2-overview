# Raspberry Pi 2 ülevaade

See repo kirjeldab praegust Raspberry Pi 2 seadistust, mida kasutatakse:

- elektri hinna kuvamiseks otse HDMI ekraanil
- tulevase kasvuhoone automaatika baasina
- turvaliseks kaugjuurdepääsuks Tailscale'i kaudu
- minimaalse avaliku kontroll-URL-i jaoks Tailscale Funneli kaudu

## Riistvara

- Seade: Raspberry Pi 2 Model B v1.1
- Andmekandja: microSD kaart Raspberry Pi OS Lite süsteemiga
- Kuvaviis: terminalipõhine täisekraani hinnavaade `tty1` peal

## Operatsioonisüsteem

- OS: Raspberry Pi OS Lite (Bookworm, 32-bit)
- Hostname: `bookworm`
- Kaugadministreerimine: SSH on lubatud

## Põhikomponendid

### 1. Elektrihinna ekraan

Eesmärk:
- tõmmata Eesti day-ahead elektrihinnad
- kuvada need kohalikul HDMI ekraanil

Andmeallikas:
- Eleringi NPS API

Teostus:
- rakendus: `elhind-display/elhind_display.py`
- konfiguratsioon: `elhind-display/config.json`
- systemd teenus: `elhind-display/systemd/elhind-screen.service`

Käitumine:
- jookseb `tty1` peal
- kuvab hinnad ühikus `c/kWh`
- kuvab hinnad käibemaksuga
- toetab tunnivaadet ja vajadusel 15 minuti vaadet
- kuvab negatiivsed hinnad nulljoonest allpool
- näitab veidi ajalugu ja kõik teadaolevad tulevased hinnad

Ekraani juhtimine:
- terminali minek: `Alt-F2`
- hinnakuvale tagasi: `Alt-F1`

Teenuse käsud:
```bash
sudo systemctl status elhind-screen
sudo systemctl restart elhind-screen
sudo systemctl stop elhind-screen
sudo systemctl start elhind-screen
```

### 2. Node-RED

Eesmärk:
- tulevane automaatikaloogika
- tulevased dashboardid ja integratsioonid

Praegune seis:
- paigaldatud
- töötab teenusena

Vaikeport:
- `1880`

### 3. Mosquitto MQTT broker

Eesmärk:
- tulevane ESP32 ja automaatika sõnumivahetus

Praegune seis:
- paigaldatud
- töötab teenusena

Vaikeport:
- `1883`

### 4. Tailscale

Eesmärk:
- turvaline kaugjuurdepääs ilma ruuteri porte suunamata
- ligipääs üle SSH ja veebiliideste

Praegune seis:
- paigaldatud
- ühendatud tailnetti

Kasutus:
- kaug-SSH
- kaugjuurdepääs Node-RED-ile
- avalik Funnel endpoint

### 5. Avalik OK endpoint

Eesmärk:
- minimaalne avalik tervisekontrolli URL

Kohalik teenus:
- kuulab `127.0.0.1:1000`
- tagastab lihtteksti:
  - `OK`

Teostus:
- rakendus: `ok-service/ok_http.py`
- systemd teenus: `ok-service/ok-http.service`

Teenuse käsud:
```bash
sudo systemctl status ok-http
sudo systemctl restart ok-http
sudo systemctl stop ok-http
sudo systemctl start ok-http
```

Avalik ligipääs:
- avalikustatud Tailscale Funneli kaudu HTTPS `443` peal
- konkreetseid Tailscale URL-e ega IP-aadresse selles repos ei avaldata

Funneli käsud:
```bash
tailscale funnel status
sudo tailscale funnel --https=443 off
sudo tailscale funnel --https=443 --bg 1000
```

## Failide paiknemine Raspberry Pi peal

### Elektrihinna kuva

- `/opt/elhind-display/elhind_display.py`
- `/etc/elhind-display/config.json`
- `/etc/systemd/system/elhind-screen.service`

### OK endpoint

- `/opt/ok-service/ok_http.py`
- `/etc/systemd/system/ok-http.service`

## Võrguvaade

### Privaatne ligipääs

- SSH: lubatud
- Node-RED: kättesaadav LAN-is ja Tailscale'i kaudu
- MQTT: mõeldud sisemiseks kasutuseks

### Avalik ligipääs

- avalikult on eksponeeritud ainult Funneli HTTPS endpoint
- ruuteris eraldi port forwardingut ei ole vaja

## Märkused praeguse hinnakuvamise kohta

Praegune elektrihinna kuva sisaldab:
- kaitset poolikute tunnihindade vastu
- tunnitulpade vahelist väikest vahet paremaks loetavuseks
- suurte hindade lühendatud kuvamist tulpades
- nulljoont negatiivsete hindade jaoks

## Hoolduse kontrollnimekiri

Kasulikud kontrollkäsud:
```bash
uname -a
cat /etc/os-release
systemctl --failed
tailscale status
tailscale funnel status
sudo systemctl status elhind-screen
sudo systemctl status ok-http
sudo systemctl status nodered
sudo systemctl status mosquitto
```

## Turvalisuse märkused

- Selles repos ei hoita paroole ega tokeneid.
- Avalik ligipääs on piiratud teadlikult lubatud Funneli endpointiga.
- Administreerimine on mõeldud toimuma SSH ja Tailscale'i kaudu.
