# Tehtävä 2.3 - Linuxin asentaminen - vaihtoehtoja

Sisällys

1. [Linux Azuressa](#linux-azuressa)
2. [Asennus USB-tikulle](#asennus-usb-tikulle)

# Linux Azuressa

Kutsulinkistä aukesi hallintapaneeli, jossa näkyi yksi virtuaalikone.

<figure><img src="../.gitbook/assets/Azure.png" alt=""><figcaption></figcaption></figure>

RDP yhteys aukesi myös ihan odotetulla tavalla

<figure><img src="../.gitbook/assets/Azure-RDP.png" alt=""><figcaption></figcaption></figure>

Samaten SSH-yhteys, kunhan ensiksi kirjoittaa salasanan oikein

<figure><img src="../.gitbook/assets/Azure-SSH.png" alt=""><figcaption></figcaption></figure>

# Asennus USB-tikulle

Latasin [Alpine Linuxin](https://www.alpinelinux.org/downloads/) täysversion (Extended), sillä live-usbilla on melko olennaista olla mahdollisimman kattava sovellusvalikoima valmiina, sillä asennustilaa ei USB-tikuilla käynnistyvissä Linuxeissa usein ole juurikaan, ja massamuistille tallennus ja luku on huomattavan hidasta.

Rufus on työkaluna tuttu, joten sen käyttö ei tuottanut mitään ihmetyksiä. Pienin USB-tikku jonka löysin sattui olemaan 32 GB, joten annoin sieltä puolet "persistent partition sizeä" käytettäväksi tallennustilana.

<figure><img src="../.gitbook/assets/Rufus-prep.png" alt=""><figcaption></figcaption></figure>

Tämän jälkeen kaivoin läppärin esiin, käväisin BIOSissa tarkastamassa koneen käynnistysasetukset, ja rupesin näpyttelemään F12-painiketta, jotta saan valita laitteen, johon käynnistän koneen.

Alpine käynnistyi hienosti ja odotetulla tavalla. Myös `setup-alpine` komento löytyi, jolla käyttöjärjestelmän olisi saanut asennettua asennettua pysyvästi.

<div>

<figure><img src="../.gitbook/assets/Alpine_Boot-Menu.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/Alpine_Init-Done.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/Alpine_LoginRoot.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/Alpine_SetupAlpine.jpg" alt=""><figcaption></figcaption></figure>

</div>

Kun olin todennut kaiken toimivan, `reboot`-komennon jälkeen kävin BIOSissa laittamassa Secure Boot -toiminnon takaisin päälle, ja Windows käynnistyi normaalisti.
