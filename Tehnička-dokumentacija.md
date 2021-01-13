# Specifikacija zahtjeva
## 2.1 Uvod
U sljedećim potpoglavljima opisana je detaljna specifikacija zahtjeva prema IEEE Std 830-1998. Software Requirements Specifications. U uvodu će se opisati će se svrha, djelokrug, definicije termina reference te opći pregled.
### 2.1.1 Svrha
Ovaj dokument prikazuje aplikaciju za korisnike Doma za starije i nemoćne osobe. Aplikaciju koriste i zaposlenici i stanari doma. Opisane će biti tehničke, softverske specifikacije i definirani korisnički zahtjevi. Obuhvatit će se i načini korištenja pojedinih korisnika aplikacije. 
### 2.1.2 Djelokrug
Aplikacija je namijenjena za sve korisnike doma, kako za zaposlenike, tako i za stanare i to pod nazivom MSDom. Ona svojim funkcionalnostima olakšava zaposlenicima rad, a stanarima boravak u domu. Isporučeni sustav će se sastojati od:
* Desktop aplikacije koja je namijenjena svim njenim korisnicima, tj. Zaposlenicima i stanarima
* Server aplikacije koja služi prvenstveno za interakciju sa bazom podataka i interakciju sa korisnicima aplikacije te prosljeđivanje podataka
* Baze podataka kojoj se može pristupiti iz same klijentske aplikacije 
### 2.1.3 Definicije
* Admin – zaposlenik koji upravlja svim korisnicima aplikacije, može vidjeti sve korisnike koji su trenutno u sustavu te unositi i brisati korisnike iz sustava
* Zaposlenik – svaki zaposlenik doma ima svoje vlastite funkcionalnosti koje se odnose na njegovo radno mjesto. Npr. Doktor može samo vidjeti evidenciju stanar te izraditi nalaze i na temelju nalaza zdravstveni karton za stanara, dok, recimo kuhar može samo sastavljati jelovnike za određeni dan
* Stanar – korisnik aplikacije koji može odrediti koji jelovnik želi jesti, kada želi poslati robu na pranje, napisati si podsjetnik za uzimanje lijeka
## 2.2 Generalni opis aplikacije
U ovom djelu objašnjene su osnovne funkcionalnosti aplikacije, kako aplikacija funkcionira za pojedinog korisnika.
### 2.2.1 Perspektiva proizvoda
Proizvod, odnosno aplikacija se sastoji od klijentske aplikacije te baze podataka. Klijentska aplikacija je namijenjena krajnjim korisnicima, dok je baza podataka izdvojena cjelina. Na aplikaciji se nalazi mnogo formi, od kojih je svaka za određenog korisnika aplikacije, za njegovu ulogu. Korisnik pomoću tih formi može raditi specifične radnje i unositi odgovarajuće podatke u bazu podataka. Baza podataka sadrži podatke koji se koriste kroz rad aplikacije i potrebni su korisnicima pri određenim radnjama. Ti se podaci svakodnevno ažuriraju.

### 2.2.2 Funkcije proizvoda
* Registracija korisnika – korisnika u bazu podataka ubacuje sam admin sustava. Ispune se svi podaci potrebni za bilo kojeg korisnika te se pritiskom na gumb unesu u bazu.
* Prijava korisnika – svaki korisnik se može prijaviti u aplikaciju dodjeljenim korisničkim imenom i lozinkom. Nakon što to unese klikne na gumb za prijavu te mu se otvori stranica, odnosno forma koja vrijedi za njega, svaki korisnik ima posebnu formu, bio on kuhar, doktor, stanar itd.
* Forme – nakon što se korisnik ulogira, dolazi na stranicu koja je za njega namijenjena te na njoj može raditi ono što je potrebno, i ne može vidjeti stranice drugih korisnika
* Admin panel – admin na svojem panelu vidi sve korisnike, te ima mogućnost dodati ih ili brisati ili im ažurirati podatke, ako oni daju zahtjev za ažuriranjem
* Ankete – provode se jednom do najviše tri puta mjesečno. Ispunjavaju ih stanari, te se u njima nalaze pitanja o osoblju i zadovoljstvu boravka u domu 
* Kuhinja – njome upravlja kuhar koji svakoga dana sastavlja nekoliko jelovnika te stanari mogu izabrati koji im od tih jelovnika najbolje paše pa će ga i dobiti
* Praonica – stanari kada žele oprati svoje rublje mogu rezervirati praonicu, te kada to naprave medicinska sestra će doći po nmjihove stvari i odnijeti ih na pranje
### 2.2.3 Karakteristike korisnika
Postoje 3 vrste korisnika koji mogu koristiti aplikaciju i to su:
1. Zaposlenik – svi zaposlenici staračkog doma
2. Stanar – svi stanari, odnosno štičenici staračkog doma 
3. Admin – zaposlenik staračkog doma koji ima najveća prava na aplikaciji
### 2.2.4 Ograničenja
Ograničenje aplikacije je vezano samo za bazu podataka koja mora uvijek biti dostupna. Za bazu podataka je potrebna i internetska veza.

## 2.3 Specifični zahtjevi

### 2.3.1 Zahtjevi specifikacija
Aplikacija ne bi trebala imati nikakvih problema s performansama, osim ako se u jednom trenutku ne dogodi preopterećenje servera zbog bilo kojeg razloga.
### 2.3.2 Logički zahtjevi nad bazom podataka
Sve vezano za bazu podataka prikazano je na ERA modelu s opiom, niže u dokumentaciji.
### 2.3.3 Obilježja aplikacije
* Dostupnost – aplikacija je dostupna uvijek, odnosno gotovo 100% vremena, uz naravno mogućnost da se pojave pogreške pri povezivanju s bazom podataka ili preopterećenje sustava. U tom se slučaju greške otklanjaju u najbržem mogućem roku i aplikacija nastavlja i dalje sa svojim radom
* Pouzdanost – aplikacija je pouzdana te prolazi niz testova prije samog puštanja u rad, kako bi se utvrdile eventualne greške ili nedostaci ako postoje. U slučaju postojanja pogrešaka one se odmah uklanjaju kako bi aplikaciju bez brige mogli koristiti krajnji korisnici
* Održavanje – aplikaciju je potrebno održavati samo u smislu unosa klijenata u bazu ili brisanja i ažuriranja baze podataka, dok ostala održavanja nisu potrebna
 
# Opis dizajna sustava

## Funkcionalnosti sustava
Sustav za rad u staračkom domu je podijeljen na 8 funkcionalnosti koje su opisane sljedećim dijagramima aktivnosti

## Prijava 
![](https://github.com/mpianec/MSDom/blob/master/slike/Dijagrami%20aktivnosti/prijava%20korisnika.png)

**Autor:** Kristijan Perković
**Opis:** Funkcionalnost prijave provjerava jeli uneseno ispravno korisničko ime, ako je provjerava unesenu lozinku i lozinku koja je spremljena u bazi podataka. U slučaju da su lozinke jednake otvara se karakterisnična forma za ulogu korisnika.

## Registracija korisnika
![](https://github.com/mpianec/MSDom/blob/master/slike/Dijagrami%20aktivnosti/registracija%20korisnika.png)

**Autor:** Kristijan Perković
**Opis:** Registraciju korisnika obavlja direktor staračkog doma. Korisnik prvo mora popuniti sva polja forme, kada je to napravio onda aplikacija provjerava koristi li se navedeno korisničko ime, ako se ne koristi direktor je uspješno registrirao korisnika.

## Rezervacija praonice 
![](https://github.com/mpianec/MSDom/blob/master/slike/Dijagrami%20aktivnosti/rezervacija%20praonice.png)

**Autor:** Matija Pianec
**Opis:** Stanar provjerava je li praonica popunjena, odnosno je li slobodna u određeno vrijeme te ako je slobodna odabire da želi rezervirati praonicu u to vrijeme. Može odabrati termin od koliko do koliko sati želi prati rublje te se može predbilježiti da dobije mail da je nekaj praonica slobodna u to vrijeme.

## Izbor jela korisnika i kuhara

![](https://github.com/mpianec/MSDom/blob/master/slike/Dijagrami%20aktivnosti/odabir%20jelovnikaKuhar.png)
 Odabir jelovnika kuhara

![](https://github.com/mpianec/MSDom/blob/master/slike/Dijagrami%20aktivnosti/odabir%20jelovnikaKorisnik.png)
 Odabir jelovnika korisnika

**Autor:** Kristijan Perković
**Opis:** Svakoga dana kuhar kreira ponudu dana na temelju jela koja je pripremio. Ponuda dana se sastoji od 3 doručka, 3 ručka i 3 večere. Stanaru je omogućeno da izabere jedno jelo iz svake kategorije. Kada odebere jelo ta se informacija prikazuje kuharu.

## Narudžba jela
![](https://github.com/mpianec/MSDom/blob/master/slike/Dijagrami%20aktivnosti/narudžba.png)

**Autor:** Kristijan Perković
**Opis:** Kuhar prvo zatraži na aplikaciji da vidi koje narudžbe od stanara ima. Zatim mu aplikacija vidi narudžbe te ih on pregleda  i posluži stanare.

## Podsjetnik
![](https://github.com/mpianec/MSDom/blob/master/slike/Dijagrami%20aktivnosti/podsjetnik.png)

**Autor:** Kristijan Perković
**Opis:** Stanar staračkog doma ima različite mogućnosti s podsjetnikom. Može ga kreirati, brisati te ažurirati ako je napisao pogrešan razlog ili ako je odabrao pogrešan datum i vrijeme.

## Funkcionalnosti doktora i medicinske sestre
![](https://github.com/mpianec/MSDom/blob/master/slike/FunkcionalnostiDoktoraIMedicinskeSestre_2.1.png?raw=true)

**Autor:** Valentino Poljak 
**Opis:** Funkcionalnosti naručiti stanovnika doma na pregled kod doktora, popunjavanje zdravstvenog kartona, naručivanje lijekova i prikaz te kreiranje narudžbenica prikazali smo dijagramom slučajeva korištenja. U sustavu sudjeluju Medicinska sestra i Doktor koji su prikazani kao actori. Doktor može popunjavati zdravstveni karton stanara doma na način da generira nalaz koji će popuniti s nazivom bolesti, dijagnozom bolesti, unosom lijeka koji je namjenjen za liječenje, kojeg može i pretražiti, te povezati nalaz sa stanarom. Također ima i mogućnost naručivanja lijekova koju obavlja dodavanjem lijeka i količine lijeka koju treba naručiti. Medicinska sestra naručuje stanare doma na pregled kod doktora tako što odabere stanara kojega želi naručiti, unese vrijeme pregleda te odabere doktora koji će obaviti pregled. Također može i pregledavati napravljene narudžbenice za lijekove te ih brisati, a može im i dodavati stavke, ažurirati stavke ili ih brisati. Također kod biranja lijeka kojeg će staviti u narudžbenicu može ga pretraživati.

## Sastavljanje i popunjavanje ankete
![](https://github.com/mpianec/MSDom/blob/master/slike/Dijagrami%20aktivnosti/kreiranje%20ankete.png) 

**Autor:** Matija Pianec
**Opis:** Nekoliko puta mjesečno se provodi anketa za zadovoljstvo stanara u domu i za odabir najboljeg radnika. Tajnik i stanar su actori, tako da tajnik sastavlja anketu na način da odabere pitanja i isprinta ih na A4 papir, a stanar kasnije samo odgovori na ta pitanja koja dobije isprintana

## Dijagram klasa

**Autor:** Matija Pianec, Valentino Poljak, Kristijan Perković
![](https://github.com/mpianec/MSDom/blob/master/slike/DijagramKlasa_2.0.png?raw=true) 

## ERA model

**Autor:** Matija Pianec
![](https://github.com/mpianec/MSDom/blob/master/slike/ERA.png?raw=true) 

Opis: Model baze podataka sastoji se od 20 tablica. Glavna tablica je tablica „Korisnik“ u kojoj se nalaze svi korisnici aplikacije, zaposlenici i stanari. To je glavna tablica zato što svaka osoba ima određene funkcije u aplikaciji koje ona radi. Tri tablice, „Pitanje“, „PitanjeSAnkete“ i „Anketa su međusobno spojene i čine zasebnu cjelinu na modelu. Oni su zasebna cjelina jer se u toj cjelini samo sastavljaju ankete od ponuđenih pitanja. 

## 2.4. Reference
Pri izradi je korišten vanjski dll- dll za kalendar s događajima (engl. event calendar).
Link na stranicu s koje je preuzet: https://www.codeproject.com/Articles/378900/Calendar-NET