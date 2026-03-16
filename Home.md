Maaliskuun puolessa välissä täytyy olla valmista
# Linkitettyjä ohjeita
Pitää kysyä Vainiolta tietosuojaselostetta varten evästeistä ja automaattisista asennuksista.

[Tietosuojaseloste ohje](https://www.innowise.fi/fi/gdprn-mukainen-rekisteri-ja-tietosuojaselosteen-malli/)

[Avoimet portit](https://serverfault.com/questions/357323/how-can-i-list-my-open-ports-on-debian)

[Debian palomuuri ohje](https://wiki.debian.org/DebianFirewall)

[OPNsense palomuuri sääntö ohjeet](https://docs.opnsense.org/manual/firewall.html)

[Noobit koittaa palomuuri asetuksia](https://www.reddit.com/r/opnsense/comments/1i86bnf/firewall_rules_for_noobs/)

[Ohjeet OPNsense palomuuriin](https://homenetworkguy.com/how-to/firewall-rules-cheat-sheet/)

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

Järjestelmästä laaditaan tietosisältöjä ja teknistä suojausta koskevat selosteet Rasekon hallintoa varten. Järjestelmään tehdään skannaus Nmap/Zenmap-sovelluksella ja dokumentoidaan tulokset.
Tehty skannaus Zenmapilla
<img width="980" height="650" alt="pythonw_9fGz6ETegb" src="https://github.com/user-attachments/assets/8c27652f-cfe6-44d5-8441-7dd97f9df035" />

## Tietosuojaseloste
Järjestelmälle laaditaan tietosuojaseloste.

[Tietosuojaseloste](https://raseko-my.sharepoint.com/:w:/g/personal/47360_edu_raseko_fi/IQBifjqUsOWnQYUlt_ZKZMwiAcDdng0i5jjvPmA7KueKgto?e=NKqKJJ)
