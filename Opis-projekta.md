# Naslov projekta?
Planiramo razviti sustav koji bi se mogao koristiti u području kriptografije, točnije za šifriranje i dešifriranje otvorenog teksta, odnosno šifrata, prema zadanom ključu. Sustav će podržavati nekoliko odabranih kriptosustava, između kojih će korisnik moći odabrati. Potom će moći unijeti otvoreni tekst/šifrat i odabrani ključ te započeti šifriranje/dešifriranje. Ovisno o načinu (de)šifriranja kod pojedinih kriptosustava, također će biti potrebno implementirati neke od metoda i algoritama koje se koriste u teoriji brojeva, kao što su traženje modularnog multiplikativnog inverza, reda elementa, primitivnog korijena i slično. Osim ovoga, planiramo implementirati i nekoliko alata za analizu šifrata. Na taj način bi se, za određene kriptosustave, aplikacija mogla koristiti i kao pomoć pri dekriptiranju (u slučaju nepoznatog ključa). Tada bi korisnik prema rezultatima analize šifrata mogao zaključiti o kojem se ključu vjerojatno radi te ga isprobati unutar same aplikacije.

## Opis funkcionalnosti sustava
U nastavku je dan detaljniji popis planiranih funkcionalnosti sustava, kao i njihov kratak opis.
### Grafičko sučelje
Planiramo izraditi grafičko sučelje, pomoću kojeg će korisnik moći zadati otvoreni tekst/šifrat te ključ koji se koristi prilikom šifriranja/dešifriranja. Unutar grafičkog sučelja, korisnik će moći odabrati jedan od podržanih kriptosustava, pri čemu će za svaki od kriptosustava prilikom implementacije biti potrebno osigurati mjesto za unos svih dijelova ključa.

### (De)šifriranje
Planiramo omogućiti (de)šifriranje (sa zadanim ključem) sljedećih kriptosustava:
-   Cezarova šifra,
-   afina šifra,
-   opća supstitucijska šifra,
-   Cezarova šifra sa ključnom riječi,
-   Vigenèreova šifra,
-   Playfairova šifra,
-   Hillova šifra,
-   stupčana transpozicija,
-   RSA,
-   ElGamalova šifra.

### Analiza šifrata
Kao pomoćne alate prilikom eventualnog dekriptiranja, planiramo implementirati sljedeće alate:

- analiza frekvencija slova, bigrama i trigrama,
- računanje indeksa koincidencije za različite duljine ključeva u Vigenèreovoj šifri te međusobnih indeksa koincidencije kao pomoć pri određivanju ključa,
- određivanje odnosa samoglasnika i suglasnika u svrhu otkrivanja dimenzija matrice (u koju je upisan otvoreni tekst) u stupčanoj transpoziciji.

### Ostalo
Osim navedenoga, planiramo omogućiti prikaz nekih statističkih podataka o korištenju aplikacije, kao što su

- prikaz najčešće korištenih kriptosustava,
- prikaz nekoliko najčešće ili nedavno korištenih ključeva za pojedine kriptosustave.