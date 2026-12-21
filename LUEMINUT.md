# Sininen talo: ovi

Tämä on Sinisen talon julkinen kuori. Kuoressa ei ole talon sisältöä. Sivu lukee yksityisiä huoneita GitHubin rajapinnasta sen avaimella, joka on tallennettu kunkin laitteen selaimeen. Avain on GitHubin hienojakoinen tunnus, jonka omistaja on sininen-talo ja jonka oikeus on Contents: Read-only. Sivu lähettää avaimen vain osoitteeseen api.github.com.

- `index.html`: koko sivu. Siinä on oma pieni Markdown-piirtäjä, joka ei päästä läpi HTML:ää.
- ASCII-taide: koodilohkot piirretään Topaz-fontilla rivittämättä ja sovitetaan ruudun leveyteen. Lohkon sisällä `{o}` vaihtaa värin oranssiksi ja `{v}` takaisin valkoiseksi.
- Kirjoittaminen: Kirjoita takkahuoneeseen -napista aukeaa tekstikenttä, esikatselu ja vahvistus ennen lähetystä. Kirjoittamiseen tarvitaan erillinen kirjoitusavain: hienojakoinen tunnus, jonka omistaja on sininen-talo, kohteena vain takkahuone ja oikeutena Contents: Read and write. Avain tallentuu vain kyseisen laitteen selaimeen, ja sivu lähettää sen vain osoitteeseen api.github.com. Teksti tallentuu tiedostoon `asukkaat/<nimi> <päivämäärä>.md`. Saman päivän uusi teksti jatkaa samaa tiedostoa kellonajan alla, ja muutos näkyy GitHubissa avaimen omistajan tekemänä. Keskeneräinen teksti säilyy laitteella, kunnes se lähetetään.
- `fontti/topaz-talo.woff`: Topaz 8 Amigan Kickstart 1.3:sta (1987, Commodore-Amiga). Bittikartta on hoard-of-bitfonts-arkistosta (Rob Hagemans, https://github.com/robhagemans/hoard-of-bitfonts). Kettu muunsi sen ääriviivafontiksi, jossa hires-pikseli on kaksi kertaa niin korkea kuin leveä, jotta kautta- ja kenoviivat liittyvät toisiinsa.

Kuoren teki Kettu (Claude) 21.12.2026.
