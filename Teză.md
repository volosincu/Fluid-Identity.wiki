# Protocol Identitate-Fluida

### Abstract
_Scopul protocolului și sistemul IF este clar și simplu: sa dovedească că o persoana A este adevărata, că este cine spune că este, și poate fi identificată de autoritățile acreditate, adică ca este de încredere. Aceasta teza demonstrează și propune ca identificarea unei persoane sa fie un concept adaptat prezentului, sa fie rapida, transparenta, accesibila și sigura (sa asigure confidențialitatea).
În adolescentă majoritatea oamenilor i-au parte la ritual comun destul de interesant: primirea unui document de identitate. În cele mai multe țări, componenta principală a acestui ritual este o înregistrare într-un registru al statului în timpul căruia se face o fotografie, iar apoi primim un document cartonat de hârtie. Aceasta hârtie trebuie reînnoita după un interval de timp, și e nevoie sa îl prezentam în multe situații, ocazii și în diferite interacțiuni cu statul, în tranzacții de vânzare-cumpărare, înscrieri pentru servicii publice și private, s.a.m.d.
Pe aceasta hârtie fiecare dintre noi are scris un nume un prenume o adresa și un cod unic. Numele fie ca ne place sau nu, suntem obligați sa îl primim de la familie, ei la rândul lor primindu-l fără a avea opțiunea de a-l alege, prenumele îl primim de la părinti, din nou fără a avea posibilitatea de a alege. Adresa este și ea trecuta pe acest document de hârtie deși multi oameni locuiesc de-a lungul vieții în ale locații.
Posibil ca aceste date sa fie mai mult sau mai putin interesante dar ele ajung sa fie de cele mai multe ori ca un semn (sau o stampila) pusa pe acea persoana, și chiar uneori, aceste date sa marcheze identitatea persoanei. Mai interesanta este **fotografia** care de multe ori poate trezi o amintire sau fi chiar un subiect de vorba sau chiar de glumit (în anumite culturi).
Rândurile de mai sus nu pregătesc un text satiric sau ceva amuzant, ele defapt descriu un fapt pe care am ajuns sa îl consideram real, ca ceva absolut deși documentul de identitate cu datele din el reprezinta un concept abstract: identificarea corectă, transparentă a unui cetățean sau entitate, este un mecanism de încapsulare și asigurare a **Încrederii**. 
În afara de a dovedi că persoana A este adevărată, că este cine spune că este, restul informațiilor ca nume, prenume, adresa ar trebui sa fie doar opționale sau la alegere, pentru ca nu au însemnătatea care societatea le-a atribuit, ele sunt doar niște date de umplutură, moștenite din vechile obiceiuri ale societății. Fie ca ma cheamă ABC sau maine îmi schimb numele în XYZ eu sunt acela și metoda prin care ma identific trebuie sa-mi permită asta._


**Cuprins**

-   [Introducere](#introducere-identitate-fluidă)
    -   [Scop](#scop)
    -   [Motivație](#motivație)
-   [Proiectare Sistem](#proiectare-sistem)
    -   [RI - Rădăcina Identității](#ri---rădăcina-identității)
    -   [NP - Nod Principal](#pn---principal-node)
    -   [NC - Nod Comun](#nc---nod-comun)
    -   [Manifold-ul](#manifold-ul)
    -   [II - Imagini Identități](#ii---imagini-identități)
    -   [Identitatea Oficială](#identitatea-oficială)
    -   [Identitatea Clonă](#identitatea-clonă)
    -   [Identitatea Umbră](#identitatea-umbră)
    -   [Identitatea Temporară](#identitatea-temporară)
    -   [Identitate Impersonalizare/Delegare](#identitate-impersonalizaredelegare)
    -   [Identitate Juridică](#identitate-juridică)
-   [Utilitate și aplicații](#utilitate-și-aplicații)
-   [Întrebări și răspunsuri](#întrebări-și-răspunsuri)
-   [Termeni](#termeni)


Introducere Identitate Fluidă
-----------------------------

Protocolul Identității Fluide (PIF) este un protocol distribuit, coeziv și universal pentru crearea de metode digitale de identitate și totodată un standard de verificare a identității. 
În cadrul PIF, identitatea este definită ca o structură care pornește de la un obiect numit Rădăcina Identității, de la baza și cu ajutorul căruia vor putea fi create diverse tipuri de identitate granulare ca documente/cărți de identitate, certificate de naștere, identități digitale și alte noi concepte de identitate. 


### Scop

PIF rezolva provocările și incompatibilitățile pe care conceptul de identitate cu implementările curente îl înfruntă în prezent.
De la documente de hârtie la conturi create pe diverse servicii de pe internet, fragmentarea și incompatibilitățile intre ele sunt norma, pentru ca aceste metode nu sunt compatibile intre ele, și nici nu oferă posibilitatea de a fi integrate.
Scopul este de a folosi un sistem care poate sa garanteze și sa asigure autenticitatea identității în același timp cu protejarea datelor private, compatibilitatea cu metodele moștenite, vechi de identificare și menținerea ritmului cu noile modalități digitale de care societatea, mediu de afaceri și antreprenorial au nevoie.
Proiectarea acestui sistem pleacă de la conceptul Rădăcinii de Identitate prin care introducem în sistem informațiile private sau publice și înregistram o entitate (persoana fizica, companie, organizație, instituție). Acțiunea de a crea o noua entitate în sistem poate fi făcută doar de un tip special de noduri pe care le vom numi Nod-uri Principale.

### Motivație

Motivația și utilitatea Protocolului Identității Fluide va fi sa faciliteze identificarea și verificarea unei entități, rapid, accesibil și într-o maniera sigura folosind un registru descentralizat, public și distribuit. Registru devine astfel disponibil pentru a fi accesat de persoanele, companiile și instituțiile care au nevoie sa efectueze verificări de identitate fără a expune sau compromite date confidențiale.


Proiectare Sistem
-----------------
Secțiunea aceasta va descrie arhitectura sistemului și interacțiunea dintre componentele constituente la un nivel înalt. 

### RI - Rădăcina Identității

Rădăcina Identității constituie o structura algebrica (un Grup). Toate entitățile care vor exista în sistem vor lua naștere din acest concept și îl vor avea la baza implementării concrete pentru ca va fi punctul de intrare în registru. Mai exact, RI va fi elementul care va conține cheia privata a entității. 
Astfel vom considera ca setul de Rădăcini a Identități va forma Grupul inițial al Identității sau Categoria inițială.
Rădăcina Identității va fi punctul de pornire pentru celelalte Imagini ale Identității și toate aceste concepte vor fi create de componenta Manifold după care for fi publicate pe rețeaua Identității Fluide în registrul distribuit.
Vezi secțiunea 2.5 pentru descriere și studiu de caz.

### NP - Nod Principal
Nodul Principal reprezinta un tip de nod în sistem care are permisiunea de a crea un obiecte Rădăcină de Identitate.

### NC - Nod Comun
Un Nod Comun este un tip de nod a cărui responsabilitate va fi sa valideze II (Imaginile Identității) împreuna cu tranzacțiile de identitate care au loc în rețea. Un NC nu va putea crea RI.

### Manifold-ul
Acest nume se referă la componenta software pe care o entitate X, activă în sistem, o poate utiliza pentru a crea propriile sale imagini de identitate.
Prin termenul de Imagini de Identitate ne referim la celelalte categorii de identități pe care o entitate le poate crea, atribui sau fi atribuite ei.
Monifold-ul este o aplicație de software client care poate fi implementată pentru a rula ca aplicație desktop și mobil, sau poate fi instalată pe un dispozitiv portabil mic, precum un dispozitiv token.
Manifold-ul va comunica cu API-ul registrului care oferă cea mai recentă stare (a Identității Fluide) sau se va conecta la sistem, va descărca, actualiza și păstra o bucată necesară a registrului pentru a avea cea mai recentă stare. 

<img alt="National card id" src="https://raw.githubusercontent.com/volosincu/volosincu.github.io/master/images/id-card-cut.jpg" width="250" height="220"/>
<img alt="National card id" src="https://raw.githubusercontent.com/volosincu/volosincu.github.io/master/images/manifold.jpg" width="360" height="540"/>

### II - Imagini Identități
Dacă Rădăcina Identității formează Categoria inițială a Identității, termenul Imaginile Identități este un nume pentru a ne referi la celelalte categorii de identități.
  - Identitatea Oficială
  - Identitatea Clonă
  - Identitatea Umbră
  - Identitatea Temporară
  - Identitate Impersonalizare
  - Identitate Juridică
 
#### Identitatea Oficială
The official identity is represented by the most know identity methods like:
  - passport
  - national id card
  - CNP (Personal Numeric Code) * Romanian identity card system
  - NIE (National Identity Number) * The United Kingdom of Great Britain and Northern Ireland
  - CIF (Fiscal Identification Code) * Romanian fiscal system
  - biometric data
  - online patterns
Datele de mai sus pot avea un dublu aspect, o parte reprezintă o informație privată la care se presupune că nimeni nu ar trebui să aibă acces la ea, cu excepția entității care o deține și a instituțiilor autorizate a statului. În realitate, aceste informații sunt schimbate în diverse tranzacții care implica o varietate de actori: o persoană/o companie și stat, între 2 entități (într-o tranzacție cumpărare-vânzare), etc. În toate aceste cazuri, informațiile private, sunt expuse și eventual verificate cu metodele, lente, centralizate oferite de instituțiile acreditate a statului.
După ce RI este creată, Manifold-ul va păstra securizată această informație pentru a face verificări la cerere. O persoană, de exemplu, va putea continua să-și folosească cartea de identitate ca înainte sau poate alege să folosească un Manifold pentru ași demonstra identitatea. În acest fel, păstrăm metoda „carte de identitate oficială” compatibilă cu rețeaua de Identitate Fluidă.

#### Identitatea Clonă
Identitatea clonă este un tip de identitate care, așa cum spune numele este o clonă a identității oficiale. Aceasta identitate dovedește că entitatea este reală, dar informațiile pe care le dezvăluie sunt fictive (imaginare sau aleatoare, generate - nume, adresă, ziua de naștere). De exemplu, o persoană celebră poate folosi o identitate clonată pentru a călători, rezerva un hotel, face cumpărături, merge la concerte, dar toate acestea folosind o Identitate Clonă care asigură autenticitatea și intenția bună a tranzacției și că persoana respectivă este reală, nu comite o fraudă. În cazul unui eveniment nedorit, autoritățile pot urmări și găsi acea persoană instantaneu, deoarece identitatea clonă este un obiect dintr-o categorie care poate fi mapată la RI (Rădăcina Identității).

#### Identitatea Umbră
Acest tip de identitate reprezintă doar o _forma_ identității și nu deține niciun tip de informații (nume, adresă, ziua de naștere, etc). Este doar un înveliș care are forma obiectului inițial dar nimic în interior. Poate fi folosit doar pentru a demonstra că entitatea entității este reală. Multe cazuri când ne identificăm, de fapt, trebuie doar să facem dovada că suntem o persoană reală înregistrată într-un registru (cum ar fi scanerul de intrare pentru birou, spital, etc), astfel încât identitatea nu este expusă și Identitatea Umbră economisește spațiu pe registrul de Identificare Fluidă, prin faptul că nu se salvează date care nu sunt folosite.

#### Identitatea Temporară
Identitatea Temporară este o Identitate Clonă sau Identitatea Umbră cu o data de expirare.

#### Identitate Impersonalizare/Delegare
În domeniul juridic actual, o entitate poate delega o alta entitate (ex. persoană sau o firmă de avocatură) pentru a reprezenta interesele sale în anumite contracte, negocieri, tranzacții, etc. Cu ajutorul registrului Fluid Identity, acesta devine o funcție a identității, fără a fi nevoie de ceva timp pierdut și documente semnate la un notar. Din Manifold am opțiunea de a delega, de a da dreptul unei entități să mă reprezinte pentru o anumită perioadă sau pentru un număr de ori, limitat. Putem sa o vedem ca la o identitate clonă a Identității Oficiale a mea, dar trimisă la altcineva, la adresa Manifold-ului a altei entități.

<img alt="National card id" src="https://raw.githubusercontent.com/volosincu/volosincu.github.io/master/images/manifold-rio-official-identities.jpg" width="630" height="370"/>

#### Identitatea juridică
Identitatea juridică poate fi văzută ca un alt tip de identitate oficială, care începe cu o RI, la fel ca identitate oficială (OI), dar funcțiile și comportamentul său diferă de Identitate oficială.
Identitatea juridică poate reprezenta entități precum:
 - colaborare
 - a venture
 - organizatie non-profit, etc
 
<img alt="National card id" src="https://raw.githubusercontent.com/volosincu/volosincu.github.io/master/images/manifold-rio-legal-identity.jpg" width="630" height="370"/>


Utilitate și aplicații
----------------------
```

1. Aducerea la zi a conceptului de identificare, la nevoile societății, mediului de afaceri și antreprenoriat
2. Servicii Financiare
3. Servicii Medicale
4. Contracte, rapoarte juridice
5. Securitatea granițelor
6. Securitate
7. Confidențialitate
8. IOT
```

Întrebări și răspunsuri
-----------------------

1. Asta înseamnă ca vor dispărea metodele prezente de identificare ca Cartea de Identitate?
`Metodele actuale vor continua sa existe împreună cu cele digitale a noului protocol. CI, pașaportul vor fi un subset a conceptului identificare.`

2. Încă sunt multi oameni care nu au experiență cu utilizarea unui calculator. Cum se vor adapta ei la această metodă?
 `Ei vor putea folosi în continuare metoda veche și cu timpul vor putea învăța treptat cum se folosește noul concept.`

3. Sistemul pare ca este prea complicat și prea complex doar pentru ca cineva sa se identifice și sa-și dovedească identitatea. Deja exista legi care sa asigure securitatea și confidențialitatea datelor, de ce nu ar fi ele suficiente?

`Protocolul Identitatea Fluida este creat pentru a fi la standardele digitale curente în care interacțiunea, comunicarea se întâmpla instantaneu, sigur și ușor fără cereri, fără birocrație. Sistemul poate fi integrat cu sisteme de plati moderne, distribuite, cu sisteme de monetizare a conținutului online, monede digitale, servicii online (bănci, asigurări, companii, instituții), etc`
Protocolul deoarece folosește un registru public deschide oportunitatea ca parți terțe ca persoane, companii și instituții sa se integreze și sa folosească în noi moduri mai inovative anumite servicii care pana acum necesitau verificare identității într-un mod birocratic și lent. 
 
Termeni
-------

[identity](https://www.merriam-webster.com/thesaurus/identity%20card) (card) - something presented to show that someone is the person they claim to be

[fluid](https://en.wikipedia.org/wiki/Fluid) - "In physics, a fluid is a substance that continually deforms (flows) under an applied shear stress, or external force. Fluids are a phase of matter and include liquids, gases and plasmas."

[entitate](https://dexonline.ro/definitie/entitate) - "Conținut de sine stătător, existență determinată (ca întindere, importanță, valoare etc.)."


[manifold](#the-manifold) În acest text cuvântul este folosit pentru a denumi o componenta software a PIF (protocolului Identitate Fluida)

"În matematică, un [manifold-ul](#https://en.wikipedia.org/wiki/Manifold) este un spațiu topologic, care la o scară destul de mică are proprietățile unui spațiu euclidian."

[1. categorie](https://dexonline.ro/definitie/categorie) "Noțiune fundamentală care exprimă proprietățile și relațiile esențiale și generale ale obiectelor și fenomenelor realității."
[2. categorie](https://ro.wikipedia.org/wiki/Categorie_(matematic%C4%83)) "Teoria categoriilor este o ramură a matematicii care încearcă să generalizeze toată matematica în termeni de categorii, indiferent ce reprezintă obiectele și săgețile lor."

[grup](https://ro.wikipedia.org/wiki/Grup_(matematic%C4%83)) - "În matematică, un grup este o mulțime echipată cu operația binară care combină orice două elemente ale ei pentru a forma un al treilea element în așa fel încât sunt satisfăcute patru condiții, denumite axiomele grupurilor, și anume închiderea, asociativitatea, identitatea și inversabilitatea. "

[juridic](#https://dexonline.ro/definitie/juridic) - "1 Care ține de legi. 2 Privitor la drept. 3 Specific dreptului. 4 De drept. 5 (Îs) Persoană ~ă Organizație sau instituție cu patrimoniu propriu și administrație de sine stătătoare, care are drepturi și obligații, printre care dreptul de a se prezenta în fața justiției."



