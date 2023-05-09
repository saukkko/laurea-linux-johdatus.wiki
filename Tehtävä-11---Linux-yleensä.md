# Sisällys

1. [Jakelupaketin valinta](jakelupaketin-valinta/)
   1. [Valinta](jakelupaketin-valinta/valinta.md)
   2. [Sovelluksista](jakelupaketin-valinta/sovelluksista.md)
   3. [Pakettienhallinta](jakelupaketin-valinta/pakettienhallinta.md)
2. [Oma jakeluni](oma-jakeluni/)
   1. [LibreHunt](oma-jakeluni/librehunt.md)
   2. [Distrochooser](oma-jakeluni/distrochooser.md)
3. [Yhteenveto](yhteenveto.md)

# Jakelupaketin valinta

Omasta mielestäni jakelun valinta on yksi suurimmista haasteista koko asennusprosessin aikana.

## Valinta

Jakelupaketin valinta ei ole yhdentekevää, vaan ensin pitää kartoittaa käyttäjän tarpeet, kuten Mikrobitin artikkelissakin todettiin. Jos käyttäjä tulee Windows tai Mac maailmasta, ja hänellä ei ole yhtään tai on vain vähän kokemusta Linuxista, pitää ensiksi opetella ajattelemaan laatikon ulkopuolelta. Mitä jos saatkin mielivaltaisesti päättää, että miltä oma työpöytäsi näyttää? Onko siinä lainkaan esimerkiksi tehtäväpalkkia, kuvakkeita, nappuloita tai valikkoja, vai onko työpöytää lainkaan?

Linux on aina perustunut avoimeen lähdekoodiin, ja ideologiaan jossa periaatteessa kuka tahansa voi muuttaa mitä tahansa osaa ohjelmasta ja mukauttaa sitä omiin tarpeisiinsa. Käytännössä tämä rooli jää jakelupakettien ylläpitäjille ja niiden kehittäjille, sekä sovelluskehittäjille, mutta se on silti mahdollista ihan kenelle tahansa. Vaikka joitain harvoja yksittäisiä sovelluksia saatetaan jaella pelkästään suljetun lähdekoodin binääripaketteina, on Linux silti avoimuutensa puolesta ainutlaatuinen. Kun ohjelmiston tai käyttöjärjestelmän toimittaja ei enää määräkään, että mitä eri nappulat tekevät ja miltä ne näyttävät, käyttäjä tavallaan vapautuu näistä kahleista ja se mahdollistaa tekemään omia päätöksiä.

Tässä kohtaa jakelupaketin valinta tulee olennaiseksi, sillä se on periaatteessa eniten rajoittava tekijä Linuxissa. Rajoittaa on tavallaan väärä sana, sillä jonkun jakelun valinta ylitse jostain toisesta ei käytännössä rajoita mitään toimintoja pois, mutta pikemminkin tarjoaa valmiin mallin taikka muotin, jolla esimerkiksi eri ohjelmistoja asennetaan ja hallitaan.

## Sovelluksista

Juuri sovellusten saatavuus ja myös hankinta on Linuxin käytössä se ensimmäinen asia, jota käyttäjä miettii Linux-asennuksen jälkeen. Muutamia kysymyksiä, joita kannattaa pohtia etukäteen:

- _Mitä toimintoja vaadin?_ Eli päivittäisessä käytössä olevat ydinsovellukset, joita vaikka Mac tai Windows-koneella suoritat. Yleensä halutaan, että nämä toimivat heti ja ilman mitään ongelmia tai ylimääräistä. Toisille tässä on pelkkä verkkoselain, toiset haluavat listata tähän video ja kuvankäsittelyohjelman.
- _Mitkä toiminnot ovat tärkeitä?_ Eli sellaiset ohjelmistot, joita käytät usein, mutta olet valmis näkemään vain kohtuullisen vaivan niiden toimintakuntoon saattamisessa.
- _Mitkä ovat toissijaisia tai vähäpätöisiä toimintoja?_ Nämä ovat yleensä sellaisia ”nice to have” -ominaisuuksia, joita ilmankin pärjää hyvin. Usein näistä on korvikkeita saatavilla, mutta niiden käyttökuntoon saattaminen voi vaatia ylimääräistä ponnistelua ja korvikkeet eivät välttämättä ole samaa laatutasoa, kuin mitä aiemmin olet tottunut. Hyviä esimerkkejä tänne kategoriaan on vaikka videopelit.
- _Mistä olen valmis luopumaan kokonaan?_ Esimerkiksi, tarvitsenko ihan varmasti Final Cut Pro tai Adobe Premiere Pro tason videoeditointiohjelmistoa, vai kelpaako kenties jokin yksinkertaisempi korvike?

Kaikkiin yllä mainittuihin kysymyksiin ei välttämättä tarvitse etsiä konkreettisia vastauksia, mutta on tärkeää kartoittaa sovellustarpeet ennen, kuin edes alkaa miettiä eri jakelupakettien tarjontaa. Jos vaadittuja ja tärkeitä on enemmän, kannattaa niiden yhteensopivuus ja saatavuus varmistaa ennen asennukseen ryhtymistä.

## Pakettienhallinta

Toinen tärkeä asia sovellusten saatavuuden jälkeen on niiden asennustapa, eli minkälainen paketinhallinta on omaan makuun sopiva. Haluatko selata ja asentaa sovelluksia store-tyyppisesti ja klikkailla sieltä mieluisat, vai haluatko enemmän läpinäkyvyyttä ja hallintaa sovelluksien asentamiseen. Mitä enemmän haluat jälkimmäistä, yleensä sitä enemmän vaikeustaso nousee.

Myös päivitykset ja tietoturva on syytä ottaa huomioon jakelupaketin valinnassa. Käyttöjärjestelmä on vain niin turvallinen kuin sen heikoin osa. Käyttöjärjestelmä koostuu ohjelmistoista, ihmiset tekevät nämä ohjelmistot, ihmiset tekevät virheitä ja joitain virheitä on mahdollista hyväksikäyttää esimerkiksi rikolliseen toimintaan.

Edellä mainitut tietoturvahaasteet saattaa olla yksi syy miksi monet jakelut noudattavat suosittua rolling release -päivitysmallia, muistuttaa DevOpsin jatkuvan toimituksen (Continuous Delivery) mallia, kuten [ZDNETin artikkelissakin](https://www.zdnet.com/article/rolling-release-vs-fixed-release-linux/) mainitaan. Tällöin tietokoneen pakettienhallintaohjelmisto vertaa asennettuja paketteja saatavilla oleviin ja osaa sitä kautta tarjota käyttäjälle päivitettyä ohjelmistoa. Edellä mainitun vastakohta on versiokohtainen päivitysmalli, jossa vain tietoturvapäivitykset julkaistaan rolling release -tyylisesti ja kaikki muut ohjelmistopaketit julkaistaan tiettyinä ajankohtina. Tämän jälkimmäisen voisi rinnastaa Windows 10:n tai Mac OS versiopäivitykseen. Molemmat käyttöjärjestelmät julkaisevat tietoturvapäivitykset heti, mutta suuremmat toiminnallisuuspäivitykset tulevat isompina versiopäivityksinä.

# Oma jakeluni

Ennen kuin tein yhtäkään testiä, päätin oman top 5 järjestyksen etukäteen:

1. Gentoo Linux
2. Alpine Linux
3. Linux From Scratch (LFS)
4. Debian Linux / Kali Linux
5. Arch Linux

Gentoo on ollut pitkään oma suosikkini, vaikka sitä en enää muutamaan vuoteen aktiivisesti ole käyttänytkään, niin se on silti vallannut ykköspaikan ikuisesti. Alpine taas noussut tukevaksi kakkoseksi etenkin sen pienen koon takia mutta myös yksinkertaisen ja nopean apk-pakettihallinan takia. Kolmossijalla oleva [Linux From Scatch](https://www.linuxfromscratch.org/lfs/) ei ole varsinaisesti jakelu, sillä käyttäjä itse rakentaa siinä toimivan Linuxin tyhjästä, eikä sitä jaella mistään tai kenenkään toimesta. Olen tämän projektin kerran saattanut maaliin, mutta siitä on jo tovi aikaa, niin voisin sen taas jossakin kohtaa aloittaa uudelleen. Nelossijaa pitää viha-rakkaussuhteella Debian-pohjaiset jakelut, etenkin Kali Linux ja itse Debian. Nämä saa eniten miinusta systemd pakotuksesta, mutta plussaa yksinkertaisuudesta ja apt-pakettihallinnan helppokäyttöisyydestä. Vitossijaa pitää Arch Linux, joka varmaan nousisi Debianin yli, jos olisin sitä ehtinyt käyttää enemmän.

Vastasin molempiin testeihin sinänsä jo vähän puolueellisesti, kun en osaa enää oikein ajatella Linuxia edes vaihtoehtona vaikkapa Windowsille tietyissä asioissa, niin vastasin kysymyksiin ehkä eri kannalta, mitä yleensä näihin vastataan. Ajattelin kaikki kysymykset siltä kannalta, että mitä haluan tai arvostan. Yleisesti ottaen, haluan täyden vapauden ja hallinnan mitä paketteja koneelleni tulee, millä versiolla ja milloin. En halua käyttää systemd:tä, ellei se ole lähes täysin välttämätöntä, kuten Kali / Debian ympäristöissä. Oma Linux-käyttöni tänä päivänä on nykyään joko Dockerissa, Raspberry PI:ssä, tai joskus harvemmin Intel NUC PC:ssä.

## LibreHunt

Mielenkiintoisesti, testitulokset [LibreHuntista ](https://librehunt.org/)osuivat periaatteessa 100 % tarkkuudella omaan järjestykseeni, sillä LFS (Linux From Scratch) ei ole oikea jakelu, vaan projekti, vaikka kysymyksiä oli vain muutama. Kieltämättä vastasin suurimaan osaan "Don't care" tai "Doesn't matter".

<figure><img src="../../.gitbook/assets/librehunt.png" alt=""><figcaption></figcaption></figure>

Qubes OS, Ubuntu Budgie tai NixOS eivät ole minulle tuttuja, enkä kyselyn tulosten perusteella niihin ihan ensimmäisenä ryntääkään. Kysymykset olivat hyviä, mutta vastausvaihtoehtoja olisi voinut olla pari enemmän.

## Distrochooser

[Distrochooserin ](https://distrochooser.de/)testissä oli jo ihan hyvin vastausvaihtoehtoja, mutta kysymykset itsessään oli ehkä vähän kehnompia. En myös ihan kaikkia tuloksia allekirjoita, esimerkiksi sitä, miksi Devuan nousee Gentoon ylitse.

<figure><img src="../../.gitbook/assets/distrochooser.png" alt=""><figcaption><p>Linkki vastauksiin: <a href="https://distrochooser.de/en/d5b68f4767a7/">https://distrochooser.de/en/d5b68f4767a7/</a></p></figcaption></figure>

# Yhteenveto

[Distrowatchin ](https://distrowatch.com/)6 kk ranking-listan mukaan, [Alpine Linux](https://alpinelinux.org/) löytyy sijalta 25, [Devuan ](https://www.devuan.org/)on sijalla 45 ja [Gentoo ](https://www.gentoo.org/)pitää sijaa 49.

Olen käyttänyt eri Linuxeja melko pitkään ja vakiintunut jo omiin tottumuksiin, niin on välillä ihan mukavaa palata katsomaan mitä eri vaihtoehtoja on tänä päivänä tarjolla. Muutamasta jakelusta kiinnostuin vähän enemmänkin ja kenties kokeilen [Atrix Linuxia](https://artixlinux.org/) lähiaikoina seuraavaksi tai katson miltä Devuan tuntuu.
