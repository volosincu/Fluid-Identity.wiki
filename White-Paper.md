# Fluid-Identity Protocol

### Abstract (google translated from romanian version)

_The purpose of the protocol and the IF system is clear and simple: to prove that a person A is true, that he is who he says he is, and can be identified by accredited authorities, ie that he is trustworthy. This thesis demonstrates and proposes that the identification of a person be a concept adapted to the present, to be fast, transparent, accessible and secure (to ensure confidentiality)._

_In adolescence, most people have a rather interesting ritual: receiving an identity document. In most countries, the main component of this ritual is a record in a state register during which a photograph is taken, and then we receive a cardboard paper document. This paper must be renewed after a period of time, and we need to present it in many situations, occasions and in different interactions with the state, in sale-purchase transactions, registrations for public and private services, s.a.m.d. On this paper each of us has written a name, a first name, an address and a unique code. Whether we like the name or not, we are obliged to receive it from the family, they in turn receiving it without having the option to choose it, we receive the first name from the parents, again without being able to choose. The address is also written on this paper document, although many people live in their locations throughout their lives. These data may be more or less interesting, but they often end up as a sign (or a stamp) placed on that person, and even sometimes, these data mark the person's identity. More interesting is photography, which can often evoke a memory or even be a topic of conversation or even a joke (only in some cultures). The above lines do not prepare a satirical text or something funny, they actually describe a fact that we came to consider real, as something absolute although the identity document with the data in it is an abstract concept: the correct, transparent identification of a citizen or entity, a Trust Encapsulation and Assurance Mechanism._

_Apart from proving that person A is true, that he is who he says he is, the rest of the information as name, surname, address should be only optional or optional, because they do not have the meaning that society has assigned them, they are just some filler data, inherited from the old habits of society. Whether my name is ABC or tomorrow I change my name to XYZ, I am the same, and the method by which I identify myself must allow me to do so._

**Table of Contents**

-   [Introduction](#introduction-fluid-identity)
    -   [Purpose](#purpose)
    -   [Motivation](#motivation)
-   [System design](#system-design)
    -   [RIO - Root Identity Object](#rio---root-identity-object)
    -   [PN - Principal Node](#pn---principal-node)
    -   [CN - Common Node](#cn---common-node)
    -   [The Manifold](#the-manifold)
    -   [II - Identity Images](#ii---identity-images)
    -   [Official Identity](#official-identity)
    -   [Clone Identity](#clone-identity)
    -   [Shadow Identity](#shadow-identity)
    -   [Temporary Identity](#temporary-identity)
    -   [Impersonation/Delegation Identity](#impersonationdelegation-identity)
    -   [Legal Identity](#legal-identity)
-   [Use cases and applications](#use-cases-and-applications)
-   [Glosary](#glosary)


Introduction Fluid Identity
---------------------------

The Fluid Identity Protocol (FIP) is an protocol for distributed, cohesive, universal identity creation and identification standard. 
FIP defines the identity notion as a structure with a root identity object from which can be generated other various, granular identity concepts like the document of identification (passport, national identity card), digital identities, and other new identity contructs.


### Purpose

FIP solves the challanges and incopatibilities that the identity concept with its current implementations faces today. Example  
From paper documents to secure accounts distributed over the internet, the fragmentation and incompatibilities are the norm. 
The purpose is to have a versatile system that can garantee and preserve authenicity along with privacy, legacy systems and keeping pass with digital requirements of today society, business and antreprenorial needs.
The design for this system has in center the root identity object (RIO) which holds the most private identity data about an entity (human, company, organization, institution) and can be created by a special category of nodes, the principal nodes (PN).

### Motivation

The use case and motivation for the Fluid Identity network would be to facilitate the identification and verification of an entity in a fast, easy and secure manner using a decentralized, distributed public identity ledger that any entity can access and hold a copy of.


System design
-------------

The current section of the document will describe a high level system design of it's main components and their use case specifications.

### RIO - Root Identity Object

The RIO is an algebraic structure that each entity that interact with the identity system has to start from, this will be the initial entry point in this ledger.
In technical terms the implementation will hold the private key of the entity.
Next we'll consider the RIO the as forming the initial Group Identity, or the initial Identity Category.
The RIO will be the starting block for the other Identity Images and both of this concepts will live and can be created from and inside the Manifold component. See section 2.5 for RIO use case and description.

### PN - Principal Node
The PN will be a type of node in the system that has the permission to create the RIO's.

### CN - Common Node
A common node will be a type of node which responsability would be to validate Identity Images and validate identity tranzactions acros the network. The CN cannot create RIO's.

### The Manifold
This name referres to the software component that an entity X that is active in the system, can create or use it's own Identities Images.
The identity images are the other categories of identities that an entity can create, assign or be asigned to. 
The Manifold at his core is an client software aplication that can be implemented to run as a desktop or mobile application, or be installed on a small portable device like a token device.
The Manifold will communicate with and API that provides the latest state of the Identity or connect to the system, download, update and keep a necessary chunk of the ladger in order to have the latest state.

<img alt="National card id" src="https://raw.githubusercontent.com/volosincu/volosincu.github.io/master/images/id-card-cut.jpg" width="250" height="220"/>
<img alt="National card id" src="https://raw.githubusercontent.com/volosincu/volosincu.github.io/master/images/manifold.jpg" width="360" height="540"/>

### II - Identity Images
If the RIO represents the initial Group Identity, or the initial Identity Category the Identity Images is just a name for the rest of the identity categories. 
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



