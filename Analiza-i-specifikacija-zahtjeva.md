# Definiranje strukture specifikacije zahtjeva

# 1. Uvod

## 1.1 Svrha
Ovaj dokument sadrži specifikaciju softverskih zahtjeva za softver namijenjen za komunikaciju i pristup liječniku opće prakse. Specifikacija zahtjeva je izrađena na temelju istraživanja jedne male tvrtke koja se želi probiti na tržište. Ciljana skupina specifikacije zahtjeva su projekt menadžeri koji će upravljati dinamikom izrade rješenja, dizajneri i programeri koji trebaju osmisliti i implementirati softversko rješenje, te testeri koji će provjeriti da rješenje uistinu ispunjava postavljene zahtjeve. Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications. (1)

## 1.2 Opseg
Danas zbog brzog tempa te mnogo obveza čovjek zanemari određene stvari u svome životu. Utvrđeno je da se briga o vlastitom zdravlju dosta zanemaruje te je to dosta očito u studentskoj populaciji. Studenti koji studiraju daleko od kuće, dalje od svoga vlastitog liječnika, ne brinu o vlastitom zdravlju sve dok nije nešto ozbiljno jer ne žele tratiti vrijeme čekajući da dođu na red u bolnici ili kod nekog drugog liječnika kojega ne poznaju. Desktop aplikacija MyDoc bi pružila mogućnost pristupa liječniku iz udobnosti vlastitog doma. Radi se o potpuno novoj aplikaciji koja bi omogućila korisnicima pristup liječnicima opće prakse te daljnje upućivanje na specijalističke pretrage kroz nekoliko klikova miša. Aplikacija bi u pravilu radila po principu pretplate, korisnici aplikacije bi imali više paketa koje mogu odabrati, a svaki od njih bi imao različite pogodnosti. Usluga se može iskoristiti i jednokratno, ali po znatno skupljim cijenama nego da su usluge obuhvaćene u sklopu jednog od paketa. Aplikaciju mogu koristiti svi, a ciljani korisnici su studenti koji će dobiti popust od 10% na određene pakete uz dostavu preslike važeće iksice. Softver neće moći pružiti hitnu medicinsku pomoć ili zamijeniti potrebu za posjetom hitnoj službi u slučajevima životno ugrožavajućih situacija. Budući da softver oslanja na online konzultacije, ne može pružiti istu razinu pouzdanosti u dijagnozi kao što bi to mogao učiniti fizički posjet liječniku. Softver bi trebao poticati korisnike, specifično studente, da se aktivno brinu o svom zdravlju nudeći im jednostavan pristup medicinskim resursima i savjetima. Softver će olakšati praćenje medicinskih informacija i povijesti pacijenata putem digitalnih zapisa, što može poboljšati koordinaciju skrbi između različitih zdravstvenih pružatelja.

## 1.3 Definicije, akronimi, skraćenice
**Telemedicina** - je sustav medicine koji se odnosi na pružanje zdravstvene skrbi putem tehnologije, omogućujući konzultacije s liječnicima putem interneta ili drugih digitalnih kanala. Riječ je o prijenosu osnovnih podataka o bolesniku računalnim mrežama, npr. slika dobivenih različitim pretragama (radiografijom, magnetskom rezonancijom, ultrazvukom i dr.). Mogu se prenositi i slike dobivene endoskopijom te preglede i razgovore s bolesnicima.
<br><br>**Desktop aplikacija** - je softversko rješenje koje se instalira i koristi na stolnim računalima ili prijenosnim računalima. Desktop aplikacija radi na nekom Operacijskom sustavu, na primjer: Windows, Linux, macOS, UNIX.
<br><br>**Redovi čekanja** - redovi čekanja se odnose na vrijeme koje pacijenti provode čekajući na medicinsku uslugu ili konzultaciju.
<br><br>**Liječnik obiteljske medicine** - je liječnik koji pruža osnovnu zdravstvenu skrb i određuje pacijentovo liječenje, obično je prva točka kontakta za pacijente, on pruža osobnu, primarnu i kontinuiranu zaštitu pojedincu, obitelji i društvenoj zajednici, neovisno o dobi, spolu i zdravstvenim potrebama.
<br><br>**Hitni prijem** - je odjel u bolnici koji pruža hitnu medicinsku pomoć pacijentima s ozbiljnim zdravstvenim stanjima. To je bolnički odjel koji je središnje mjesto u bolnici za prijam, obradu i zbrinjavanje hitnih bolesnika bez obzira na uputnu dijagnozu, nastao integracijom hitnih bolničkih službi na jednom mjestu. Na odjelu se provode razni diferencijalno-dijagnostički i terapijski postupci te pregled liječnika specijalista.
<br><br>**Pretplata** - je periodično plaćanje za pristup određenim uslugama ili sadržajima.
<br><br>**Iksica** - studentska iskaznica ili iksica je javna isprava kojom se dokazuje status studenta, ona je neprenosiva, što znači da ju može koristiti isključivo osoba na čije ime glasi. Kršenje pravila o korištenju iskaznice smatra se njezinom zlouporabom. Studentske iskaznice se podižu u studentskoj referadi. 
<br><br>**Ciljani korisnici** - je specifična skupina korisnika prema kojoj je usmjerena marketinška strategija ili proizvod, to je osnovni skup potencijalnih kupaca ili klijenata, oni koji će predstavljati srž marketinga.

## 1.4 Reference
1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841

## 1.5 Struktura dokumenta
U poglavlju 2. MyDoc stavljamo u kontekst i opisujemo interakciju s korisnicima ali i drugim sustavima, softverskim rješenjima, hardverom, i komunikacijskim tehnologijama. Zatim, na sažet način opisujemo osnovne funkcije koje će Evaluation Manager izvršavati, karakteristike korisnika koji će koristiti softver, te ograničenja koja mogu utjecati na sam razvoj softverskog rješenja.
<br><br>U poglavlju 3. definirani su funkcionalni zahtjevi za softversko rješenje na onoj razini kako bi dizajneri i programeri mogli započeti s osmišljavanjem i implementacijom rješenja, a testeri osmislili testne slučajeve.
<br><br>U poglavlju 4. definirani su nefunkcionalni zahtjevi za softversko rješenje koji služe dizajnerima i programerima kao predložak u kojem smjeru razvijati softver.
<br><br>U poglavlju 5. prikazan je wireframe grafičkog sučelja MyDoc koji prikazuje način interakcije korisnika s MyDoc.

# 2. Općeniti opis

## 2.1 Perspektiva proizvoda
Naša aplikacija "MyDoc" predstavlja inovativno softversko rješenje u kontekstu pružanja zdravstvene skrbi putem telemedicinskih usluga. Ona je već integrirana u veći sustav zdravstvene skrbi. "MyDoc" funkcionira kao dodatak postojećim zdravstvenim sustavima, pružajući korisnicima pristup liječnicima opće prakse i olakšavajući daljnje upućivanje na specijalističke pretrage. Aplikacija radi u sinergiji s postojećim zdravstvenim sustavima, pružajući korisnicima dodatnu mogućnost pristupa zdravstvenoj skrbi. Zahtjevi cjelokupnog sustava uključuju integraciju s medicinskim evidencijama pacijenata radi sigurnog i točnog dijagnosticiranja te praćenja medicinskih povijesti pacijenata. Sučelje između "MyDoc" aplikacije i nadređenog sustava omogućava razmjenu podataka o pacijentima i medicinskim informacijama, osiguravajući koordinaciju i kontinuitet skrbi. "MyDoc" aplikacija ima mogučnost jednostavnog dijeljenja podataka između uređaja. 

## 2.2 Funkcije proizvoda
Korisnik koji se prijavi putem korisničkog imena i lozinke ima mogučnost odabrati jedan od 6 različitih usluga. Te usluge su: health basic, health advanced, health premium, konzultacije sa liječnikom opće prakse, usluga mobilnog vađenja krvi i izlazak na lokaciju korisnika. Svaka usluga ima svoju cijenu. Aplikacija će imati mogućnost pregleda dostupnih liječnika što će pružati korisnicima mogućnost pregleda profila i dostupnosti liječnika opće prakse i specijalista te odabir onog koji im najbolje odgovara. Aplikacija će imati mogućnost online konzultacija što mogućava korisnicima zakazivanje i sudjelovanje u online konzultacijama s liječnicima putem video poziva ili chat funkcije.

<br>Korisnik će imati mogučnost upravljanja medicinskom poviješću tako da će moći unijeti, pregledati i ažurirati svoju medicinsku povijest, uključujući dijagnoze, terapije i rezultate pretraga. Liječnici će moći uputiti korisnike na specijalističke pretrage ili druge medicinske usluge.
Korisnici će moći pregledati rezultate medicinskih pretraga putem aplikacije te savjetovati se s liječnikom. Korisnici će moći pratiti propisane terapije, postavljanje podsjetnika za uzimanje lijekova te komunikaciju s liječnikom o eventualnim promjenama u terapiji.

<br>Administratorima će biti omogućeno upravljanje korisničkim računima, uključujući brisanje i promjenu pristupnih podataka. Administratori će također imati uvid u statističke podatke o korištenju aplikacije, poput broja korisnika, broja konzultacija i vrsta pruženih usluga.

## 2.3 Karakteristike korisnika
Ovo softversko rješenje namijenjeno je na korištenje svima, ali ciljana skupina su studenti. Studenti će definitivno činiti većinu korisnika na ovoj aplikaciji. Ovu aplikaciju će definitivno koristiti i stari ljudi, ljudi u mirovini, koji nisu u stanju napuštati svoj dom zbog zdravstvenih poteškoća. Nekakva pretpostavka je da će aplikaciju koristiti razne osobe, pogotovo oni koji žele bez puno gubljenja vremena voditi brigu o svome zdravlju. Osobe koje dosta putuje te digitalni nomadi će isto biti jedni od korisnika ove aplikacije. Većina studenata će biti tehnički pismena i sa lakoćom će koristiti sve što im aplikacija nudi pošto je većina današnjih studenata odrasla sa mobitelom. Stariji ljudi će definitivno imati određene poteškoće tokom korištenja aplikacije zbog slabije tehničke pismenosti te same starosti. Digitalni nomadi će sa lakoćom koristiti aplikaciju zbog svog obrazovanja te same tehničke pismenosti. Doktori opće medicine su važan dio aplikacije, oni bi isto trebali biti tehnički pismeni kako bi mogli voditi video pozive, mijenjati određenu terapiju ili status pacijenta.

## 2.4 Ograničenja
Pošto softversko rješenje MyDoc treba sadržavati medicinsku povijest svojih korisnika ono zapravo zahtjeva integraciju s postojećim informacijskim sustavima u zdravstvenim ustanovama ili drugim povezanim sustavima. Ovo može biti ograničavajuće ako postojeći sustavi nisu kompatibilni ili zahtijevaju složene prilagodbe. Aplikacija radi sa osjetljivim i privatnim medicinskim podacima, nalazima svakog korisnika zbog čega će zahtijevati dodatne mjere sigurnosti i certifikacije kako bi se osiguralo pouzdano i sigurno funkcioniranje aplikacije.

## 2.5 Pretpostavke i ovisnosti
Vrlo vjerojatno može doći do toga da se zakonska regulativa koja se odnosi na zaštitu privatnosti podataka, telemedicinske usluge ili druge relevantne zakonske propise promijeni. To može utjecati na zahtjeve dokumenta, kao što su zahtjevi za sigurnost i zaštitu privatnosti podataka. Ne možemo zaboraviti sam tehnološki napredak i mogućnost pojavljivanja boljih i naprednijih sustava za integraciju te same promjene u standardima i praksama razvoja softvera. Može doći do promjene korisničkih potreba, pošto se one stalno mijenjaju. To bi zahtijevalo da se softversko rješenje prilagodi novim korisničkim potrebama. Može doći do daljnjeg rasta potrebe za telemedicinskim uslugama zbog čega će se samo softversko rješenje morati prilagoditi da podrži mnogo veći broj korisnika te da radi sa mnogo većom bazom podataka.

## 2.6 Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

# 3. Funkcionalni zahtjevi

Identifikator | FZ-1
-|-
Zahtjev | dada
Obrazloženje | dadada
Način provjere | fasfa
Prioritet [1-5] | 1
Izvor/Porijeklo | dasfsf

Identifikator | FZ-2
-|-
Zahtjev | dada
Obrazloženje | dadada
Način provjere | fasfa
Prioritet [1-5] | 1
Izvor/Porijeklo | dasfsf

Identifikator | FZ-3
-|-
Zahtjev | dada
Obrazloženje | dadada
Način provjere | fasfa
Prioritet [1-5] | 1
Izvor/Porijeklo | dasfsf

Identifikator | FZ-4
-|-
Zahtjev | dada
Obrazloženje | dadada
Način provjere | fasfa
Prioritet [1-5] | 1
Izvor/Porijeklo | dasfsf

Identifikator | FZ-5
-|-
Zahtjev | dada
Obrazloženje | dadada
Način provjere | fasfa
Prioritet [1-5] | 1
Izvor/Porijeklo | dasfsf

Identifikator | FZ-6
-|-
Zahtjev | dada
Obrazloženje | dadada
Način provjere | fasfa
Prioritet [1-5] | 1
Izvor/Porijeklo | dasfsf

Identifikator | FZ-7
-|-
Zahtjev | dada
Obrazloženje | dadada
Način provjere | fasfa
Prioritet [1-5] | 1
Izvor/Porijeklo | dasfsf

Identifikator | FZ-8
-|-
Zahtjev | dada
Obrazloženje | dadada
Način provjere | fasfa
Prioritet [1-5] | 1
Izvor/Porijeklo | dasfsf

## 3.1 Dinamika realizacije softvera
