# Fluid-Identity


The Fluid Identity Protocol (FIP) is an protocol for distributed, cohesive, universal identity creation and identification standard. 
FIP defines the identity notion as a structure with a root identity object from which can be generated other various, granular identity concepts like the document of identification (passport, national identity card), digital identities, and other new identity contructs.


Table of Contents
	1.   Introduction
		1.1   Purpose
		1.2   Requirements
		1.3   Terminology
		1.4   Overall Operation

1. Introduction

1.1 Purpose

FIP solves the challanges and incopatibilities that the identity concept with its current implementations faces today. Example  
From paper documents to secure accounts distributed over the internet, the fragmentation and incompatibilities are the norm. 
The purpose is to have a versatile system that can garantee and preserve authenicity along with privacy, legacy systems and keeping pass with digital requirements of today society, business and antreprenorial needs.
The design for this system has in center the root identity object (RIO) which holds the most private identity data about an entity (human, company, organization, institution) and can be created by a special category of nodes, the principal nodes (PN).


1.2 Motivation

The use case and motivation for the Fluid Identity network would be to facilitate the identification and verification of an entity in a fast, easy and secure manner using a decentralized, distributed public identity ledger that any entity can access and hold a copy of.

2. System design

2.1 RIO (Root Identity Object)
The RIO is an algebraic structure that each entity that interact with the identity system has to start from, this will be the initial entry point in this ledger.
In technical terms the implementation will hold the private key of the entity.
Next we'll consider the RIO the as forming the initial Group Identity, or the initial Identity Category.
The RIO will be the starting block for the other Identity Images and both of this concepts will live and can be created from and inside the Manifold component. See section 2.5 for RIO use case and description.

2.2 PN (Principal Node)
The PN will be a type of node in the system that has the permission to create the RIO's.

2.3 CN (Common Node)
A common node will be a type of node which responsability would be to validate Identity Images and validate identity tranzactions acros the network. The CN cannot create RIO's.

2.4 The Manifold
This name referres to the software component that an entity X that is active in the system, can create or use it's own Identities Images.
The identity images are the other categories of identities that an entity can create, assign or be asigned to. 
The Manifold at his core is an client software aplication that can be implemented to run as a desktop or mobile application, or be installed on a small portable device like a token device.
The Manifold will communicate with and API that provides the latest state of the Identity or connect to the system, download, update and keep a necessary chunk of the ladger in order to have the latest state.


2.5 II (Identity Images)
If the RIO represents the initial Group Identity, or the initial Identity Category the Identity Images is just a name for the rest of the identity categories. 
  - Official Identity
  - Clone Identity
  - Shadow Identity
  - Temporary Identity
  - Judiciary Identity
  - Legal Identity
  - Impersonation Identity
 
2.5.1 Official Identity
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

2.5.2 Clone Identity
 -- TODO 
2.5.3 Shadow Identity
 -- TODO 
2.5.4 Temporary Identity
 -- TODO 
2.5.5 Judiciary Identity
 -- TODO 
2.5.6 Legal Identity
 -- TODO 
2.5.7 Impersonation Identity


3. Use cases and applications
  Institutional upgrade for current society, bussines and antreprenorial needs  
  IOT
  medical services
  legal contracts
  border security
  security
  privacy
  -- TODO 

4. Question and Answers
-- TODO 



