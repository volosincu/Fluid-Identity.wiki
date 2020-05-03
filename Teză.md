# Protocol Identitate-Fluida

Protocolul Identității Fluide (PIF) este un protocol distribuit, coeziv și universal pentru crearea de metode digitale de identitate și totodată un standard de verificare a identității. 
În cadrul PIF, identitatea este definită ca o structură care pornește de la un obiect numit Rădăcina Identității, de la baza și cu ajutorul căruia vor putea fi create diverse tipuri de identitate granulare ca documente/cărți de identitate, certificate de naștere, identități digitale și alte noi concepte de identitate. 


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
    -   [Clone Identity](#clone-identity)
    -   [Shadow Identity](#shadow-identity)
    -   [Temporary Identity](#temporary-identity)
    -   [Impersonation/Delegation Identity](#impersonationdelegation-identity)
    -   [Legal Identity](#legal-identity)
-   [Use cases and applications](#use-cases-and-applications)
-   [Glosary](#glosary)


Introducere Identitate Fluidă
-----------------------------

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
Dacă Rădăcina Identității formează Categoria inițiala a Identității, termenul Imaginile Identități este un nume pentru a ne referi la celelalte categorii de identități.
  - 
  - 
  - 
  - 

  - Official Identity
  - Clone Identity
  - Shadow Identity
  - Temporary Identity
  - Judiciary Identity
  - Legal Identity
  - Impersonation Identity
 
#### Official Identity
The official identity is represented by the most know identity methods like:
  - passport
  - national id card
  - CNP (Personal Numeric Code) * Romanian identity card system
  - NIE (National Identity Number) * The United Kingdom of Great Britain and Northern Ireland
  - CIF (Fiscal Identification Code) * Romanian fiscal system
  - biometric data
  - online patterns
The data above can have a double aspect, one one side represents a private information that allegedly no one should have access to it, except the entity own it and the state instututions. In reality this information is exchanges not only between the entity (a person or a company) and the state but also between 2 entities (in a buy-sell transaction) or from a company with an person. In all this cases, the so called private information, is disclosed and eventually or possible verified with state centralized mechanisms of validation.
The RIO will be created and will hold this private information secure make it accessible only on demand. A person for example will be able to continue to use it's id card as before or chose to use a Manifold to prouve it's identity. This way we keep the legacy "official id card" method compatible with the Fluid Identity network and old legacy identification way.

#### Clone Identity
The Clone Identity is a type of identity that, as it name states is a clone of the Official Identity. It prouves that the entity is real but the information that it discloses is fictional (imaginary or random generated - name, address, birthday). For example a famous person might use a cloned identity to travel, book a hotel, do shopping, go to concerts but all this using a clone identit(y/ies) that assure the authenticity and genuie good intention of the tranzaction and that the person is real and isn't commiting a fraud. In case of an undesired event the authorities can trace and find that person instantly as the Clone Identity is a object in a category that can be mapped to the RIO. 

#### Shadow Identity
This type of identity is a shallow light form of identity that doesn't hold any type of information (name, address, birthday, etc). It's just a empty shell. It can only be used just to prove that the entity is real. Many cases when we identify ourselves in fact we just need to prouve that we are a real person registred in some ledger (like the entry scanner for office, hospital, statium) so in this manner the identity is not exposed and the Shadow Identity saves space on the Fluid Identity ledger by not saving data used only once and that is not in fact needed.

#### Temporary Identity
The TI is a cloned or shadow identity that has an expire date.

#### Impersonation/Delegation Identity
In the current legal domain an entity can delegate a person or a advocacy firm to represent it's interests in some contract, negotiation, deal, etc. With Fluid Identity ledger this became a function of the identity without the need for some time wasted and some paperwork at a notary. From my personal Manifold I can delegate or give the right for some entity to represent me for a given period or for a limited number of times. We can think of a clone identity from my RIO but sent to someone else Manifold address id.

<img alt="National card id" src="https://raw.githubusercontent.com/volosincu/volosincu.github.io/master/images/manifold-rio-official-identities.jpg" width="630" height="370"/>

#### Legal Identity
The legal identity can be seen as other type official identity in the sesnse that it starts with a RIO as the Official Identity (OI) but it's functions and behaviour differ from the OI (Official Identity).
The Legal Identity can represent entities like:
 - a venture
 - collaboration
 - non profit organization, etc
 
<img alt="National card id" src="https://raw.githubusercontent.com/volosincu/volosincu.github.io/master/images/manifold-rio-legal-identity.jpg" width="630" height="370"/>


Use cases and applications
--------------------------
```
1. Institutional upgrade for current society, bussines and antreprenorial needs  
2. Financial services
3. Medical services
4. Legal contracts
5. Border security
6. Security
7. Privacy
```

Question and Answers
--------------------

1. Will the current forms of identity disapear?

`The current forms of id will live along and inside the new framework. Card id, passaport will became a subset in the identity concept.`

2. There are many persons that still don't have experience using computers. How they will adapt to this concept?
 
`They can still use the legacy forms and with time learn the concepts of new system.`

3. The system looks like an over engineering work for just identify someone. There are already laws and policies in place that cover security and privacy issues.

`Fluid Identity protocol is targeted for a digital connected world where interaction between different entities has to happend fast, transparent, compatible with new communication means like fast distributed transactions, monetized content, digital currencies.
The Fluid Identity network is the API that institution, companies (banks, recruitment companies, utilities companies) and individuals can integrate in their applications and even use to develop further concepts on this protocol.`


Glosary
-------

[identity](https://www.merriam-webster.com/thesaurus/identity%20card) (card) - something presented to show that someone is the person they claim to be

[fluid](https://en.wikipedia.org/wiki/Fluid) - "In physics, a fluid is a substance that continually deforms (flows) under an applied shear stress, or external force. Fluids are a phase of matter and include liquids, gases and plasmas."

[entity](https://www.merriam-webster.com/thesaurus/entity) - "being or existence, especially when considered as distinct, independent, or self-contained"

[manifold](#the-manifold) In this paper the word is used as name and designate the software component of the Fluid Identity network.
"In mathematics, a [manifold](#https://en.wikipedia.org/wiki/Manifold) is a topological space that locally resembles Euclidean space near each point."

[1. category](https://www.merriam-webster.com/dictionary/category) any of several fundamental and distinct classes to which entities or concepts belong
[2. category](https://en.wikipedia.org/wiki/Category_theory) "Algebraic structures, with their associated homomorphisms, form mathematical categories."

[group](https://en.wikipedia.org/wiki/Group_theory) - "In mathematics, a group is a set equipped with a binary operation that combines any two elements to form a third element in such a way that four conditions called group axioms are satisfied, namely closure, associativity, identity and invertibility."

[legal](#https://www.merriam-webster.com/thesaurus/legal) - "following or according to the rules"



