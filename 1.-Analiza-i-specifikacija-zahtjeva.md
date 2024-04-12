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
U poglavlju 2. MyDoc stavljamo u kontekst i opisujemo interakciju s korisnicima ali i drugim sustavima, softverskim rješenjima, hardverom, i komunikacijskim tehnologijama. Zatim, na sažet način opisujemo osnovne funkcije koje će MyDoc izvršavati, karakteristike korisnika koji će koristiti softver, te ograničenja koja mogu utjecati na sam razvoj softverskog rješenja.
<br><br>U poglavlju 3. definirani su funkcionalni zahtjevi za softversko rješenje na onoj razini kako bi dizajneri i programeri mogli započeti s osmišljavanjem i implementacijom rješenja, a testeri osmislili testne slučajeve.
<br><br>U poglavlju 4. definirani su nefunkcionalni zahtjevi za softversko rješenje koji služe dizajnerima i programerima kao predložak u kojem smjeru razvijati softver.
<br><br>U poglavlju 5. prikazan je wireframe grafičkog sučelja MyDoc koji prikazuje način interakcije korisnika s MyDoc.

# 2. Općeniti opis

## 2.1 Perspektiva proizvoda
Naša aplikacija "MyDoc" predstavlja inovativno softversko rješenje u kontekstu pružanja zdravstvene skrbi putem telemedicinskih usluga. Ona će biti integrirana u veći sustav zdravstvene skrbi. "MyDoc" će funkcionirati kao dodatak postojećim zdravstvenim sustavima, pružajući korisnicima pristup liječnicima opće prakse i olakšavajući daljnje upućivanje na specijalističke pretrage. Aplikacija će raditi u sinergiji s postojećim zdravstvenim sustavima, pružajući korisnicima dodatnu mogućnost pristupa zdravstvenoj skrbi. Zahtjevi cjelokupnog sustava će uključivati integraciju s medicinskim evidencijama pacijenata radi sigurnog i točnog dijagnosticiranja te praćenja medicinskih povijesti pacijenata. Sučelje između "MyDoc" aplikacije i nadređenog sustava  će omogućiti razmjenu podataka o pacijentima i medicinskim informacijama, osiguravajući koordinaciju i kontinuitet skrbi. "MyDoc" aplikacija će imati mogučnost jednostavnog dijeljenja podataka između uređaja. 

## 2.2 Funkcije proizvoda
Korisnik koji se prijavi putem korisničkog imena i lozinke ima mogučnost odabrati jedan od 6 različitih usluga. Te usluge su: health basic, health advanced, health premium, konzultacije sa liječnikom opće prakse, usluga mobilnog vađenja krvi i izlazak na lokaciju korisnika. Svaka usluga ima svoju cijenu. Aplikacija će imati mogućnost pregleda dostupnih ugovorenih liječnika što će pružati korisnicima mogućnost pregleda profila i dostupnosti liječnika opće prakse i specijalista te odabir onog koji im najbolje odgovara. Aplikacija će imati mogućnost slanja obavijesti direktno na mail korisnika.

<br>Korisnik će imati mogučnost pregleda medicinske povijesti te će moći vidjeti na koju su uslugu trenutno pretplaćeni. Korisnici će moći pregledati rezultate medicinskih pretraga putem aplikacije te savjetovati se s liječnikom. Korisnici će moći pratiti propisane terapije, postavljanje podsjetnika za uzimanje lijekova te komunikaciju s liječnikom o eventualnim promjenama u terapiji.

<br>Liječnik će imati mogučnost upravljanja medicinskom povijesću korisnika za kojega je zadužen tako da će moći unijeti, pregledati i ažurirati medicinsku povijest, uključujući dijagnoze, terapije i rezultate pretraga korisnika. Liječnici će imati pristup mailu svakog pacijenta tako da mogu poslati link za video poziv. Liječnici će moći uputiti korisnike na specijalističke pretrage ili druge medicinske usluge. 

<br> Bilo kakve poteškoće koje se jave tokom korištenja aplikacije se prosljeđuju developer timu aplikacije. Developer tim aplikacije ima admin privilegije te potpunu kontrolu nad aplikacijom.

## 2.3 Karakteristike korisnika
Ovo softversko rješenje namijenjeno je na korištenje pacijentima i liječnicima opće medicine. Specifično ciljana skupina pacijenata su studenti, ali je aplikacija namijenjena svim pacijentima koji žele uštediti na vremenu ili zbog udaljenosti od vlastitog liječnika otići na pregled. Pacijenti i liječnici bi trebali biti tehnički pismeni kako bi s lakočom mogli koristiti aplikaciju. Pacijenti i liječnici se razlikuju po samom obrazovanju na temu medicinskog obrazovanja. Od liječnika se očekuje visok stupanj medicinskog  obrazovanja kako bi mogli pomoći pacijentima, a pacijenti će vjerojatno imati slabije medicinsko obrazovanje. Korisnici sa statusom pacijenta će moći gledati svoju medicinsku povijest, svoje terapije, odabrati jednu od usluga koje aplikacija nudi, stvarati zahtjev za pregledom te odabrati jednog od ugovorenih i dostupnih liječnika opće prakse. Korisnici sa statusom liječnika opće prakse će moći vidjeti mail od korisnika koji ih odabere te tako će moći slati poruke i linkove na video pozive za svoje pacijente. Liječnici će moći mijenjati medicinsku povijest korisnika, određene terapije, dijagnoze, vidjeti koju uslugu svaki pacijent ima, uređivati zahtjeve za pregled te rezultate raznih pretraga korisnika.

## 2.4 Ograničenja
Pošto softversko rješenje MyDoc treba sadržavati medicinsku povijest svojih korisnika ono zapravo zahtjeva integraciju s postojećim informacijskim sustavima u zdravstvenim ustanovama ili drugim povezanim sustavima. Ovo može biti ograničavajuće ako postojeći sustavi nisu kompatibilni ili zahtijevaju složene prilagodbe. Aplikacija radi sa osjetljivim i privatnim medicinskim podacima, nalazima svakog korisnika zbog čega će zahtijevati dodatne mjere sigurnosti i certifikacije kako bi se osiguralo pouzdano i sigurno funkcioniranje aplikacije.

## 2.5 Pretpostavke i ovisnosti
Vrlo vjerojatno može doći do toga da se zakonska regulativa koja se odnosi na zaštitu privatnosti podataka, telemedicinske usluge ili druge relevantne zakonske propise promijeni. To može utjecati na zahtjeve dokumenta, kao što su zahtjevi za sigurnost i zaštitu privatnosti podataka. Ne možemo zaboraviti sam tehnološki napredak i mogućnost pojavljivanja boljih i naprednijih sustava za integraciju te same promjene u standardima i praksama razvoja softvera. Može doći do promjene korisničkih potreba, pošto se one stalno mijenjaju. To bi zahtijevalo da se softversko rješenje prilagodi novim korisničkim potrebama. Može doći do daljnjeg rasta potrebe za telemedicinskim uslugama zbog čega će se samo softversko rješenje morati prilagoditi da podrži mnogo veći broj korisnika te da radi sa mnogo većom bazom podataka.

## 2.6 Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

# 3. Funkcionalni zahtjevi

Identifikator | FZ-1
-|-
Zahtjev | Sustav će omogućiti prijavu liječnicima i pacijentima
Obrazloženje | Korisnik vrši prijavu u aplikaciju na temelju odabranog korisničkog imena i lozinke ili ako prvi puta obavlja prijavu u aplikaciju onda koristi zadane podatke koje aplikacija nudi ovisno o tome je li pacijent ili liječnik opće medicine. Nakon prijave preko vlastito odabranog korisničkog imena i lozinke korisnik će imati pristup određenim funkcijama aplikacije, ovisi o ulozi u kojoj se nalazi korisnik, softver će imati različite funkcije za pojedinačnu ulogu. Ako se korisnik prijavi kao pacijent tada će imati sve funkcije koje ima pacijent. Pregledavanje vlastite medicinske povijesti, određenu terapiju, rezultate vlastitih pretraga te stvaranje zahtjeva za pregled. Korisnik koji se prijavi kao liječnik opće medicine imat će sve funkcije koje ima liječnik opće medicine nekog pacijenta. Pripadajuće funkcije te uloge su pregled i uređivanje medicinske povijesti pacijenta, uređivanje terapije, rezultate pretraga. Liječnik će moći vidjeti koliko osoba je njega odabralo, uređivati sam zahtjev za pregledom te će moći vidjeti mail svakog od svojih pacijenata i tako ih kontaktirati vezano uz savjetovanje.
Način provjere | Upis ispravnih samostalno odabranih korisničkih podataka treba omogućiti prijavu u aplikaciju. Nakon uspješne prijave u aplikaciju trebao bit biti omogućen daljni rad u aplikaciji, ovisno o korisniku koji se prijavljuje, pacijent ili liječnik opće medicine.
Prioritet [1-5] | 1
Izvor/Porijeklo | Developer tim aplikacije

[![FZ-1](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/15b6878c1a3a7b3a77804390f05c88d8.png)](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/15b6878c1a3a7b3a77804390f05c88d8.png)

Identifikator | FZ-2
-|-
Zahtjev | Sustav će omogućiti unos novog korisničkog imena i lozinke te unos osobnih i medicinskih podataka pacijentima i liječnicima
Obrazloženje | Svaki liječnik koji prvi puta pristupa aplikaciji će dobiti iste podatke za prijavu u sustav. Nakon što se obavi prijava liječnik odabire novo korisničko ime i vlastitu lozinku te unosi medicinske i osobne podatke (email, broj telefona, radno mjesto). Svaki pacijent koji po prvi puta koristi aplikaciju će dobiti iste podatke za prijavu u aplikaciju. Nakon što tako obave prijavu morati će odabrati novo korisničko ime i lozinku te unijeti osobne i medicinske podatke (zdravstvena iskaznica, email za kontakt, broj telefona). Nakon toga liječnik ili pacijent se ponovno prijavljuju u aplikaciju pomoću odabranih korisničkih imena i lozinki. Dalje će moći koristiti određene funkcije aplikacije ovisno o tome koju ulogu imaju, liječnik opće medicine ili pacijent.
Način provjere | Upis već zadanih korisničkih podataka za ulogu pacijenta ili liječnika opće prakse treba omogućiti prijavu u aplikaciju te bi trebali dalje moći unijeti nove podatke, novo korisničko ime i lozinku te unijeti osobne i medicinske podatke. Nakon toga se vrši ponovna prijava u aplikaciju pomoću odabranog korisničkog imena i lozinke. Nakon uspješne prijave u aplikaciju trebao bi biti omogućen daljni rad u aplikaciji, ovisno o korisniku koji se prijavljuje, pacijent ili liječnik opće medicine.
Prioritet [1-5] | 1
Izvor/Porijeklo | Developer tim aplikacije

Identifikator | FZ-3
-|-
Zahtjev | Sustav će omogućiti odabir i pretplatu na jednu od ponuđenih zdravstvenih usluga te prikaz na koju su uslugu točno pretplaćeni svakom autentificiranom pacijentu
Obrazloženje | Pacijenti odmah čim se ulogiraju u aplikaciju imati će odmah prikazane ponuđene zdravstvene usluge. Pacijentima će biti omogućena fleksibilnost u odabiru paketa koji najbolje odgovaraju njihovim potrebama i financijskim mogućnostima. Prije nego što odaberu ikakvu uslugu, u desnom gornjem kutu ispod imena će im pisati da nemaju aktivnu uslugu. Pacijenti će imati na raspolaganju jednu od mjesečnih usluga ili odabir jednokratne usluge uz nešto višu cijenu. Nakon što odaberu svoju uslugu i odrade plaćanje, u desnom gornjem kutu ispod svoga imena će im pisati koju uslugu trenutno imaju i nakon toga će imati na raspolaganju odabir jednog od dostupnih i ugovorenih liječnika opće medicine
Način provjere | Nakon što se pacijenti ulogiraju u aplikaciju pomoću vlastitog korisničkog imena i lozinke trebao bi odmah na ekranu vidjeti ponuđene usluge koje nudi aplikacija. Isto tako trebali bi vidjeti u gornjem desnom kutu ispod svoga imena da nemaju aktivnu uslugu. Trebaju odabrati jednu od ponuđenih usluga te obaviti plaćanje. Nakon što uspješno obave plaćanje na ekranu bi im se trebalo pokazati lista dostupnih i ugovorenih liječnika te na gornjem desnom kutu ispod svoga imena će vidjeti da imaju jednu od dostupnih usluga.
Prioritet [1-5] | 2
Izvor/Porijeklo | Developer tim aplikacije

[![FZ-3](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/9ee31cda1c3df6b601ae5163dec06c7e.png)](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/9ee31cda1c3df6b601ae5163dec06c7e.png)

Identifikator | FZ-4
-|-
Zahtjev | Sustav će omogućit odabir jednog od dostupnih i ugovorenih liječnika svakome autentificiranom pacijentu
Obrazloženje | Nakon što se pacijent uspješno prijavi u aplikaciju te obavi plaćanje odabrane usluge, na početnom ekranu će moći vidjeti listu liječnika na kojoj mora odabrati jednoga od ponuđenih i ugovorenih liječnika opće medicine. Nakon odabira jednog od liječnika moći će stvarati i slati zahjteve za pregled tome liječniku.    
Način provjere | Nakon što se pacijent uspješno prijavi u aplikaciju preko vlastitog korisničkog imena i lozinke te odabere i obavi plaćanje jedne od usluga trebao bi moći vidjeti listu svih dostupnih i ugovorenih liječnika. Nakon što pacijent odabere svoga liječnika trebao bi moći stvarati i slati zahtjeve tome liječniku. 
Prioritet [1-5] | 1
Izvor/Porijeklo | Developer tim aplikacije

[![FZ-4](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/00a4d1e9e382292ca898717815584f92.png)](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/00a4d1e9e382292ca898717815584f92.png)

Identifikator | FZ-5
-|-
Zahtjev | Sustav će omogućiti stvaranje zahtjeva za pregled svim autentificiranim pacijentima
Obrazloženje | Nakon što se pacijent uspješno prijavi u aplikaciju i obavio je odabir i plaćanje svoje usluge te odabir svoja liječnika, imati će mogućnost stvaranja zahtjeva za pregled i slanje toga zahtjeva svome liječniku. U zahtjev će opisati svoj problem. Liječnik kada primi zahtjev trebao bi ga pročitati te odmah ići poslati pacijentu na mail link na zoom poziv. Gdje bi dalje pacijent trebao detaljnije objasniti svoj problem svome liječniku. Opis u zahtjevu služi kao kratak naputak liječniku, da dobije generalnu informaciju što je problem.
Način provjere | Nakon uspješne prijave pacijenta preko vlastitog korisničkog imena i lozinke te odrađenog odabira i plaćanja usluge i odabira vlastitog liječnika, pacijent bi trebao moći stvoriti zahtjev za pregled. U zahjtev stavlja opis svoga problema te zahjtev ide direktno liječniku kojega je odabrao. 
Prioritet [1-5] | 2
Izvor/Porijeklo | Developer tim aplikacije

[![FZ-5](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/46bf1d390cdc2645f7192c916e177f03.png)](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/46bf1d390cdc2645f7192c916e177f03.png)

Identifikator | FZ-6
-|-
Zahtjev | Sustav će omogućiti pregled liste zahtjeva za pregled svakom autentificiranom liječniku
Obrazloženje | Liječnik kada se uspješno prijavi u aplikaciju će odmah na ekranu imati pregled svih zahtjeva koje je dobio od svojih pacijenata. Moći će vidjeti ime i prezime pacijenta, status zahtjeva je li u novi, u tijeku ili gotov te će moći vidjeti kratak opis zahtjeva kojega je napisao pacijent. Liječnik će moći otvoriti svaki od zahtjeva te u njemu dopisivati i uređivati stvari ovisno o nalazima, rezultatima pretraga koje dobije te na temelju razgovora sa pacijentom.
Način provjere | Nakon što se liječnik uspješno prijavi u aplikaciju pomoću odabranog korisničkog imena i lozinke trebao bi odmah na ekranu imati pregled svih zahtjeva koje je dobio od svojih pacijenata.
Prioritet [1-5] | 3
Izvor/Porijeklo | Developer tim aplikacije

[![FZ-6](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/b69995f59c50dc7d0f93745c46f5245f.png)](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/b69995f59c50dc7d0f93745c46f5245f.png)

Identifikator | FZ-7
-|-
Zahtjev | Sustav će omogućiti uređivanje svih zahtjeva za pregled svakom autentificiranom liječniku
Obrazloženje | Liječnik nakon što se uspješno prijavi u aplikaciju, odmah na ekranu će vidjeti sve zahjteve koje je dobio od pacijenata. Nakon što klikne na jedan u njemu će moći dodavati određene informacije koje su bitne za pacijenta. Unosi informacije na temelju dobivenih nalaza svoga pacijenta, na temelju pretraga i drugo. Mijenja status samog zahtjeva u tijeku ili gotov, ovisi je li još na tom pacijentu ili je pacijentu bolje. 
Način provjere | Nakon što se liječnik uspješno prijavi u aplikaciju preko vlastitog korisničkog imena i lozinke trebao bi imati pregled svih zahtjeva za pregled koje je dobio od svojih pacijenata. Trebao bi moći kliknuti na svaki od njih te tako ući u sam zahtjev gdje će moći uređivati i dodavati određene informacije bitne za pacijenta.
Prioritet [1-5] | 1
Izvor/Porijeklo | Developer tim aplikacije

[![FZ-7](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/617d64d1915a38bc3cabc26846e31980.png)](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/617d64d1915a38bc3cabc26846e31980.png)

Identifikator | FZ-8
-|-
Zahtjev | Sustav će omogućiti pregled statističkih podatka korištenja pojedine medicinske usluge developer timu aplikacije
Obrazloženje | Developer timu aplikacije će biti omogućen uvid u podatke o tome koju točno uslugu koristi koji korisnik, koliko korisnika koristi koju uslugu te će moći sve te podatke vidjeti u obliku grafa.
Način provjere | Član developer tima bi se trebao prijaviti u aplikaciju preko admin korisničkog imena i admin lozinke, nakon čega bi trebao vidjeti koju od ponuđenih medicinskih usluga ima svaki od korisnika te će moći sve te podatke vidjeti u obliku grafa. 
Prioritet [1-5] | 3
Izvor/Porijeklo | Developer tim aplikacije

Identifikator | FZ-9
-|-
Zahtjev | Sustav će omogućiti pregled svih zahtjeva za pregled koje je napravio pacijent 
Obrazloženje | Pacijent kad se uspješno prijavi u aplikaciju te odabere i plati uslugu, odabere liječnika, na ekranu će vidjeti zahtjeve za pregled koje je poslao svome liječniku, ako ih ima. Vidjeti će svoje ime i prezime, opis koji je stavio te status zahtjeva. Novi, znaći da ga liječnik još nije vidio, u tijeku, znači da liječnik pregledava zahtjev ili čeka nalaze pretraga koje je pacijent obavio, gotov, znači da mu je liječnik pomogao sa medicinskim problemom.
Način provjere | Nakon što se pacijent uspješno prijavi u aplikaciju pomoću vlastitog korisničkog imena i lozinke, odabrane i plaćene usluge i odabranog liječnika, trebao bi vidjeti zahtjeve koje je napravio za liječnika, ako je napravio ikakav zahtjev. Trebao bi vidjeti svoje ime i prezime, opis te status zahtjeva.
Prioritet [1-5] | 3
Izvor/Porijeklo | Developer tim aplikacije

## 3.1 Dinamika realizacije softvera
U inicijalnoj verziji softvera bit će realizirani oni zahtjevi s najvećim prioritetom, a to su:

* FZ-1 - Sustav će omogućiti prijavu liječnicima i pacijentima
* FZ-2 - Sustav će omogućiti unos novog korisničkog imena i lozinke te unos osobnih i medicinskih podataka pacijentima i liječnicima
* FZ-3 - Sustav će omogućiti odabir i pretplatu na jednu od ponuđenih zdravstvenih usluga te prikaz na koju su uslugu točno pretplaćeni svakom autentificiranom pacijentu
* FZ-4 - Sustav će omogućit odabir jednog od dostupnih i ugovorenih liječnika svakome autentificiranom pacijentu
* FZ-5 - Sustav će omogućiti stvaranje zahtjeva za pregled svim autentificiranim pacijentima
* FZ-7 - Sustav će omogućiti uređivanje svih zahtjeva za pregled svakom autentificiranom liječniku

<br>U narednim verzijama planirano je ostvarenje preostalih zahtjeva:

* FZ-6 - Sustav će omogućiti pregled liste zahtjeva za pregled svakom autentificiranom liječniku
* FZ-8 - Sustav će omogućiti pregled statističkih podatka korištenja pojedine medicinske usluge developer timu aplikacije
* FZ-9 - Sustav će omogućiti pregled svih zahtjeva za pregled koje je napravio pacijent  

# 4. Nefunkcionalni zahtjevi

## 4.1 Izgled softvera
NFZ-1 – sustav će koristit formalan i korporativan stil

NFZ-2 - sustav će interakciju s korisnikom provoditi preko grafičkog sučelja

## 4.2 Sigurnost i privatnost
NFZ-3 – Sustav će upotrebljavati podatke o studentima u skladu sa odredbama GDPR-a

## 4.3 Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva.

# 5. Skice

[![FZ-1](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/15b6878c1a3a7b3a77804390f05c88d8.png)](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/15b6878c1a3a7b3a77804390f05c88d8.png)

[![FZ-3](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/9ee31cda1c3df6b601ae5163dec06c7e.png)](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/9ee31cda1c3df6b601ae5163dec06c7e.png)

[![FZ-4](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/00a4d1e9e382292ca898717815584f92.png)](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/00a4d1e9e382292ca898717815584f92.png)

[![FZ-5](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/46bf1d390cdc2645f7192c916e177f03.png)](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/46bf1d390cdc2645f7192c916e177f03.png)

[![FZ-6](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/b69995f59c50dc7d0f93745c46f5245f.png)](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/b69995f59c50dc7d0f93745c46f5245f.png)

[![FZ-7](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/617d64d1915a38bc3cabc26846e31980.png)](https://github.com/foivz/pi2024-zadace-ibasljan22/blob/master/Documentation/617d64d1915a38bc3cabc26846e31980.png)