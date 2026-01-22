[Tietosuojaseloste ohje](https://www.innowise.fi/fi/gdprn-mukainen-rekisteri-ja-tietosuojaselosteen-malli/)

[Avoimet portit](https://serverfault.com/questions/357323/how-can-i-list-my-open-ports-on-debian)

[Debian palomuuri ohje](https://wiki.debian.org/DebianFirewall)

# Palomuurit
Pääsyä Debian-palvelimelle rajoitetaan tietotekniikkapalveluiden ylläpitämän reunapalomuurin säännöillä. Tiivistetysti säännöt ovat seuraavat:

Internet -> DEBIAN/NGINX:HTTPS
TCP port 443 is the standard, default port for TCP port 443 is the standard, default port for [HTTPS]

Sisäverkko -> DEBIAN/PostgreSQL:5432
Kaikki -> DEBIAN/SSH
DEBIAN/NODE -> Internet/paikkatietopalvelin:HTTPS
Muu liikenne -> DEBIAN estetty
Palomuurisääntöjen toimivuutta testataan rakentamalla OPNsense-palomuuri.

# Kyberturvallisuuden ylläpitämien
Järjestelmästä laaditaan tietosisältöjä ja teknistä suojausta koskevat selosteet Rasekon hallintoa varten. Järjestelmään tehdään skannaus Nmap/Zenmap-sovelluksella ja dokumentoidaan tulokset.

# Tietosuojaseloste
Järjestelmälle laaditaan tietosuojaseloste.