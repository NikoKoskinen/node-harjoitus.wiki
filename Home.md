# Node-asennus
Node asennettaan osoitteesta:
- https://nodejs.org/en/download
Tuotantoympäristössä kannattaa käyttää uusinta LTS-versiota.

# Globaalit kirjastot
Sovelluskehityksen aikana kannattaa ajaa sovellusta **Nodemon**-komennon avulla. Se käynnistää palvelimen aina, kun sovelluskoodi tallennetaan. Asennus tehdään globaalisti, jolloin nodemon -komento on käytettävissä kaikissa projekteissa, eikä sitä tarvitse asentaa erikseen joakiseen projektiin.
Asennus tehdään komennolla `npm install nodemon -g`.

# Uuden projektin alkutyöt
Github-repositorioon ei tallenneta sovelluksen vaatimia asennettavia kirjastoja, jotta muut voivat rakentaa sevelluksen oikeita kirjastoja hyödyntämällä
luodaan tiedosto `package.json` ,Jossa on vain tarvittavat sovelluksen ja sen käyttämien kirjastojen tiedot. se luodaan komennolla `npm init`.
Komento kysyy käyttäjältä joitakin tietoja sovelluksesta, kuten versionumeron ja repositorion osoitteen. Kysymyksiin voi antaa haluamansa vastauksen tai hyväksyä oletusarvot `Enter`-näppäimellä.
Jos sovellus käyttää asennettavia (ulkoisia) kirjastoja, ne asennetaan **npm**-repositoriosta komenolla `npm install`-**kirjaston-nimi**.
`Install komennon voi lyhentää `i`-kirjaimella`.

## Express ja Express Handlebars
Harjoituksessa luodaan palvelin, joka käyttää **Express**-palvelinkirjastoa ha mallineiden moottorina toimii **Express Handlebars**-kirjasto.
Ne asennetaan heti projektin alussa:
`npm install expres`
`npm istall express-handlebars`

Projektia varten luodaan hakemistorakenne:
* `public` -hakemisto projektin (repositorion) juuri hakemistoon
* `public` -hakemiston alle hakemistot: `css`, `javascript`, `images` ja `icons`
* `views` - hakemisto projektin juurihakemistoon
* `views` - hakemiston alle `layouts`-hakemisto

Jos käytetään kirjastojen oletus määrityksiä, luodaan `layouts`-hakemistoon tiedosto `main.handlebars`, johon tallennetaan sivujen yhteiset ominaisuudet
(head). `Views`-hakemistoon luodaan varsinaiset sivut, joiden tiedototyypiksi annetaan `.handlebars`.
