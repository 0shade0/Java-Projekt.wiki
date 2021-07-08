
# Krypt
Krypt je aplikacija kojom se za odabrane kriptosustave može provoditi šifriranje otvorenog teksta ili dešifriranje šifrata, ovisno o odabranom ključu. Osim toga, nudi i druge funkcionalnosti koje mogu pomoći u dekriptiranju (u slučaju nepoznatog ključa), kao što su analiza teksta ili automatsko otkrivanje nekih (vjerojatnih) parametara ključa prema upisanom šifratu.

## Popis funkcionalnosti sustava
Prilikom pokretanja aplikacije, prikazuje se uvodna stranica vidljiva na slici ispod. U gornjoj navigacijskoj traci moguće je odabrati jedan od podržanih kriptosustava ili alate za analizu teksta.


![Uvodni prikaz](https://github.com/0shade0/Java-Projekt/blob/main/images/uvodna.PNG)

 Kao što je vidljivo, podržani kriptosustavi  su 
-   Cezarova šifra,
-   Afina šifra,
-   Opća supstitucijska šifra,
-   Cezarova šifra sa ključnom riječi,
-   Vigenèreova šifra,
-   Playfairova šifra,
-   Hillova šifra,
-   Stupčana transpozicija,
-   RSA,
-   ElGamalova šifra.

Od alata za analizu teksta, dostupne su
- analiza frekvencija slova, bigrama i trigrama,
- računanje indeksa koincidencije za različite duljine ključeva u Vigenèreovoj šifri te međusobnih indeksa koincidencije kao pomoć pri određivanju ključa,
- određivanje odnosa samoglasnika i suglasnika u svrhu otkrivanja dimenzija matrice (u koju je upisan otvoreni tekst) u stupčanoj transpoziciji.

## (De)šifriranje
Prilikom odabira jednog od dostupnih kriptosustava, prikazuje se prozor sa svim dostupnim alatima za određeni kriptosustav. Kao primjer, ispod je prikazan izgled kalkulatora stupčane transpozicije.

![Stupčana transpozicija](https://github.com/0shade0/Java-Projekt/blob/main/images/stupcana.PNG)

### Kalkulator
U centralnom dijelu prikaza nalaze se svi elementi potrebni za šifriranje, odnosno dešifriranje teksta zadanom šifrom. Dostupni elementi su

1. *Dio za unos ključa.* U ovom dijelu dostupni su elementi za unos svih dijelova ključa, ovisno o odabranom kriptosustavu. Na primjer, u slučaju stupčane transpozicije, ključ se zadaje tako da se prvo odabere željeni broj stupaca, a potom permutacija tih stupaca.
2. *Prikaz ključa.* U ovom dijelu se prikazuje trenutno odabrani ključ. Primjerice, ovdje je to trenutna permutacija stupaca. U slučaju stupčane transpozicije, ključ se ispisuje zelenom bojom ukoliko je dobro odabran i šifriranje je moguće (niti jedan stupac se ne ponavlja), a u suprotnom crvenom.
3. *Povijest korištenih ključeva.* Prikazuje se pet različitih najkasnije korištenih ključeva. U ovom dijelu je također moguće odabrati jedan od njih, pritiskom na odgovarajući gumb, čime se odabrani ključ učitava i moguće ga je koristiti za daljnje (de)šifriranje.
4. *Polje za unos i prikaz otvorenog teksta.*
5. *Gumbi za pokretanje procesa šifriranja i dešifriranja.*
6. *Polje za unos i prikaz šifrata.*

Ovisno o odabiru šifre, ovi elementi se donekle razlikuju, a kod nekih šifri su dostupni i dodatni alati. Primjerice, kod Vigenèreove šifre, vidljive na slici ispod, dostupan je i alat za pronalazak (vjerojatne) duljine ključa koji se pokreće pritiskom na odgovarajući gumb.

![Vigenere](https://github.com/0shade0/Java-Projekt/blob/main/images/vigenere.PNG)

Također, u ovom kalkulatoru se povijest korištenih ključeva prikazuje u padajućem izborniku, pomoću kojeg je također moguće odabrati jedan od njih za (de)šifriranje. Osim toga, dostupne su i neke druge opcije specifične za ovaj kriptosustav, kao na primjer odabir šifriranja pomoću ponavljajućeg ključa ili Vigenèreovog kvadrata te mogućnost odabira zadanog jezika (engleski, hrvatski ili njemački jezik).

### Opisi i graf performansi
U stupcu s lijeve strane, prikazani su sljedeći elementi

7. *Kratak opis zadanog kriptosustava.* Ovisno o odabranoj šifri, u ovom dijelu su vidljive neke općenite napomene vezane uz odabrani kriptosustav, primjerice njegov povijesni razvoj ili način šifriranja i dešifriranja.
8. *Upute za korištenje kalkulatora.* U ovom dijelu, prikazane su upute o korištenju odabranog kalkulatora, kao što su način pokretanja šifriranja ili dešifriranja. Također, ovisno o kriptosustavu, ovdje su vidljive i napomene o pravilnom odabiru ključa.
9. *Graf performansi.* Za svaki kriptosustav, provedene su simulacije i mjerenje vremena izvršavanje šifriranja/dešifriranja, ovisno o duljini otvorenog teksta/šifrata ili broju znamenaka dijelova ključa, ovisno o odabranoj šifri. Pritiskom na gumb *Osvježi graf*, simulacije se ponovno provode te se prikazuje novi graf, s rezultatima nove simulacije.

### Konzola i bilješke
U stupcu s desne strane, dostupni su sljedeći elementi

10. *Konzola za ispis obavijesti.* Unutar ove konzole, prikazuju se sve važne informacije o korištenju aplikacije. Primjerice, ovdje se ispisuju sve poruke greške zbog kojih (de)šifriranje nije bilo moguće provesti, kao što su krivi unos ključa ili pogrešan unos otvorenog teksta/šifrata, na primjer u slučaju sadržavanja nedozvoljenih znakova. Također, prikazuje se poruka za svaki uspješno provedeni postupak (de)šifriranja. Svaka poruka u konzoli sadrži vremenski žig, kako bi korisnik mogao znati točno vrijeme njenog ispisa.
11.  *Bilješke.* U ovom dijelu korisnik može upisivati proizvoljan tekst. Primjerice, koristi li aplikaciju za dekriptiranje nekog šifrata, ovdje može zapisati sve uočene pravilnosti, vjerojatne podatke o ključu koje je do sada otkrio i slično. Pomakom klizača moguće je povećati ili smanjiti font, a pritiskom na gumb *Očisti*, sav tekst iz bilješki se briše.

## Alati za analizu teksta
Odabirom gumba *Analiza Teksta* u navigacijskoj traci, dostupno je još nekoliko alata za analizu teksta koji mogu pomoći pri dekriptiranju. Prikaz ovog dijela vidljiv je na slici ispod. Kao i kod ostalih kalkulatora, u lijevom stupcu se prikazuju općenite napomene o analizi teksta te informacije o frekvencijama slova, bigrama i trigrama u različitim jezicima (hrvatski, engleski i njemački jezik) te upute o korištenju. S desne strane je ponovno dostupna konzola i bilješke.

![Analiza teksta](https://github.com/0shade0/Java-Projekt/blob/main/images/analiza.PNG)

U donjem okviru za unos teksta, korisnik unosi željeni tekst (u pravilu će to biti šifrat). Potom stiskom gumba može odabrati *Očisti*, čime se uneseni tekst briše, ili *Analiziraj*, čime započinje postupak analize teksta. U donjem lijevom kutu dostupan je ispis omjera samoglasnika i suglasniku u unesenom tekstu. U gornjem lijevom kutu, ispisuju se sva slova, bigrami i trigrami pronađeni u tekstu te njihove frekvencije. Tada je moguće odabrati jedan od bigrama ili trigrama, nakon čega se u unesenom tekstu drugom bojom označavaju sve pojave odabranog bigrama ili trigrama.