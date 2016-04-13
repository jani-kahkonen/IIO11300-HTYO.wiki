# IIO11300-HTYO

## 1. Käyttötarkoitus
Sovelluksen avulla käyttäjät voivat syöttää haluamaansa tietoa tietokantaan (esim. Verkkokauppojen tiedonsyöttö tai varastointi). Sovelluksen ideana on olla sopiva mahdollisimman moneen erilaiseen käyttötarkoitukseen. Tarkoituksena on ottaa mahdollisimman vähän kantaa siihen, millaista tietoa syötetään.

## 2. Käyttötapauskaavio
![](http://student.labranet.jamk.fi/~H9575/IIO11300/kuvat/UseCase.png)

## 3. Vuokaavio
![](http://student.labranet.jamk.fi/~H9575/IIO11300/kuvat/ActivityDiagram.png)

## 4. Arkkitehtuuri
Sovellus käyttää 3-kerros arkkitehtuuria. (client layer, business layer ja data layer)
![](http://student.labranet.jamk.fi/~H9575/IIO11300/kuvat/Architecture.png)

## 5. Tietokannat
Sovellus käyttää kahta yksinkertaista taulua jotka ovat account ja item taulu.

CREATE TABLE account
(
  id INT NOT NULL AUTO_INCREMENT,
  email VARCHAR(64) NOT NULL,
  pword VARCHAR(64) NOT NULL,
  fname VARCHAR(64) NOT NULL,
  lname VARCHAR(64) NOT NULL,
  rdate DATETIME NOT NULL,
  PRIMARY KEY (id)
); 


CREATE TABLE item
(
  id INT NOT NULL AUTO_INCREMENT,
  iname VARCHAR(64) NOT NULL,
  rdate DATETIME NOT NULL,
  PRIMARY KEY (id)
);


## 6. Käyttöliittymä
![](http://student.labranet.jamk.fi/~H9575/IIO11300/kuvat/kayttoliittyma.jpg)
Luonnos käyttöliittymästä.

## 7. Kirjastot
Sovellus käyttää oletus kirjastoja.
* MySQL

## 8. Aikataulu
| VKO | Aika | Tehtävä |
|:----:|:----:|:----:|
| 11 | 5 h | Alustava suunnitelma |
| 12 | 10 h | Tarkennettu suunnitelma |
| 13 | 20 h | Käyttöliittymä |
| 14 | 20 h | Sovelluslogiikka |
| 15 | 5 h | Testaus |
Arvio käytettävästä ajasta 60 h.