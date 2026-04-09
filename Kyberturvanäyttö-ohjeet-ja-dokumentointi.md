
## Palomuurit
Pääsyä Debian-palvelimelle rajoitetaan tietotekniikkapalveluiden ylläpitämän reunapalomuurin säännöillä. Tiivistetysti säännöt ovat seuraavat:

* Internet -> DEBIAN/NGINX:HTTPS
* Sisäverkko -> DEBIAN/PostgreSQL:5432
* Kaikki -> DEBIAN/SSH
* DEBIAN/NODE -> Internet/paikkatietopalvelin:HTTPS
* Muu liikenne -> DEBIAN estetty

```
192.168.231.80/24 Debian Testikone
192.168.231.200   OPNSense
```

Palomuurisääntöjen toimivuutta testataan rakentamalla OPNsense-palomuuri.


Firewall/Rules/WAN

```
Port 443 HTTPS (Port 80 HTTP)
Action: Pass
Interface: WAN
Protocol: TCP
Source: Any
Destination: 192.168.231.80
Destination port: 443
Description: Allow HTTPS to Debian 
```

```
Satunnaiset portit estetty
Action: Block
Interface: WAN
Protocol: Any
Source: Any
Destination: 192.168.231.80
Destination port: Any
Description: Block other WAN traffic
```


Firewall/Rules/LAN

```
Port 5432 PostgreSQL
Action: Pass
Protocol: TCP
Source: LAN net
Destination: 192.168.231.80
Port: 5432
Description: Allow PostgreSQL from lan 
```

```
Port 22
Action: Pass
Protocol: TCP
Source: Any
Destination: 192.168.231.80
Port: 22
Description: Allow SSH
```

Firewall/Rules/Outbound
```
Action: Pass
Source: 192.168.231.80
Destination: Any
Port: 443
Description: Allow outbound HTTPS
```

## Kyberturvallisuuden ylläpitämien
[Ohjeita skannaukseen](https://nmap.org/book/port-scanning-tutorial.html)

[Lisä ohje](https://www.techtarget.com/searchsecurity/feature/How-to-use-Nmap-to-scan-for-open-ports)

[Lisä ohje](https://medium.com/@riteshs4hu/a-step-by-step-guide-to-nmap-scanning-for-beginners-45d00dd759f9)

```" A newbie can start out with a command as simple as nmap <target>"```

Tehty skannaus Zenmapilla

Kuva tuloksesta, vaikuttaisi siis toimivan 
<img width="980" height="650" alt="pythonw_9fGz6ETegb" src="https://github.com/user-attachments/assets/8c27652f-cfe6-44d5-8441-7dd97f9df035" />

## Tietosuojaseloste
Järjestelmälle laaditaan tietosuojaseloste.

[Tietosuojaseloste](https://raseko-my.sharepoint.com/:w:/g/personal/47360_edu_raseko_fi/IQBifjqUsOWnQYUlt_ZKZMwiAcDdng0i5jjvPmA7KueKgto?e=NKqKJJ)


[Powerpoint](https://raseko-my.sharepoint.com/:p:/r/personal/51585_edu_raseko_fi/_layouts/15/Doc.aspx?sourcedoc=%7BF34C2369-F6AB-42A9-8D16-57C4330BEA06%7D&file=Mit%C3%A4%20tehtiin.pptx&action=edit&mobileredirect=true&wdOrigin=APPHOME-WEB.DIRECT%2CAPPHOME-WEB.UNAUTH%2CAPPHOME-WEB.BANNER.UPLOAD&wdPreviousSession=9698f5b4-81d1-4bfe-8009-7f7514ef02b0&wdPreviousSessionSrc=AppHomeWeb&ct=1775717893985)