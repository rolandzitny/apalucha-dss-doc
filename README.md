# DSS Platform – high-level architektúra

**Verzia:** 0.1 – pracovný architektonický baseline  
**Dátum:** 6. december 2026  
**Stav:** Návrh na technické pripomienkovanie; nejde ešte o produkčne schválený low-level design  
**Primárny trh:** Slovensko; do budúcna potenciálne Česká republika  
**Prvá cieľová skupina:** približne 15 domovov sociálnych služieb (DSS)

---

## 1. Účel dokumentu

Cieľom je zjednotiť produktové a architektonické východiská, ktoré sme doteraz definovali, a navrhnúť zrozumiteľnú high-level architektúru pre diskusiu s tímom a následný design a development.

Dokument rozlišuje tri kategórie:

- **Dohodnutý smer** – princíp, na ktorom sme sa v diskusii zhodli.
- **Odporúčaný návrh** – technické riešenie, ktoré navrhujeme, ale treba ho ešte potvrdiť.
- **Open Point** – rozhodnutie alebo doménový detail, ktorý zámerne odkladáme.

Zámerne zatiaľ nedefinujeme všetky moduly, features, use cases, detailné workflow ani databázové tabuľky.

![High-level AWS architektúra DSS Platform](aws-high-level-architecture.svg)

Samostatný diagram je priložený aj ako [SVG](aws-high-level-architecture.svg) a [PNG náhľad](aws-high-level-architecture.png).

## 2. Produktová vízia a rozsah

Budujeme jednu univerzálnu SaaS platformu pre viacerých poskytovateľov sociálnych služieb. Prvá verzia bude zameraná na DSS. Platforma má byť pripravená na neskoršie rozšírenie na ďalšie typy zariadení sociálnych služieb bez vytvárania novej platformy.

### 2.1 Základné produktové oblasti

**Spoločný platformový základ (Platform Core)**

- správa organizácií a zariadení;
- identita používateľov a prístupové oprávnenia;
- väzby používateľov na organizácie a zariadenia;
- základná HR identita zamestnancov ako samostatný doménový koncept; plnohodnotné HR procesy sa môžu doplniť neskôr ako samostatná doména/modul;
- aktivácia modulov a licenčné oprávnenia;
- audit a spoločné technické služby;
- správa dokumentov ako spoločná platformová schopnosť.

**Primárna doména – práca s klientom**

- Client Management – centrálna evidencia identity klienta a jeho histórie;
- Healthcare – zdravotná agenda a súvisiaca starostlivosť;
- Social Care – sociálna agenda, dokumentácia a individuálne plánovanie.

**Podporná doména – Facility Management**

- prevádzka zariadenia;
- skladová evidencia liekov, zdravotníckeho a ostatného materiálu;
- základné obstarávanie a objednávky.

Presné rozdelenie týchto oblastí na samostatné licencované moduly, submoduly a features zostáva otvorené. V prvej fáze pracujeme s týmito oblasťami ako s high-level doménami.

### 2.3 Cieľové používateľské skupiny

**Prvá fáza:** administrátori zariadenia/organizácie, vedenie, zdravotnícky personál, sociálni pracovníci a podľa potreby prevádzkový personál pre základnú evidenciu objednávok a skladu.

**Budúce rozšírenia:** skladníci, opatrovatelia, HR/personálne oddelenie, ekonomika, kuchyňa/stravovanie, ďalšie prevádzkové roly a prípadne externí používatelia. Roly a permissions sa budú definovať neskôr; architektúra má podporovať nové roly bez zmeny základného autorizačného modelu.

### 2.4 Hranica medzi skladom a zdravotnou agendou

- Facility Management vlastní skladové dáta: zásoby liekov a materiálu, príjem, výdaj, objednávky a pohyby zásob.
- Healthcare vlastní klientsky zdravotný kontext: liek priradený klientovi, zdravotné záznamy a evidencia zdravotnej starostlivosti.
- Tieto domény sa môžu integrovať, ale nemajú zdieľať internú logiku ani si priamo meniť tabuľky.

### 2.2 Princíp štandardizovanej funkcionality

Produkt má poskytovať štandardizovanú funkcionalitu. Zariadenia si môžu aktivovať rôzne moduly, ale zákazníci nemajú dostávať individuálne vetvy alebo zákaznícke verzie toho istého modulu.

Konfigurácia má byť obmedzená na nevyhnutné prevádzkové údaje (napr. názov zariadenia, oddelenia, kapacity a podobne), nie na vytváranie individuálnych procesov pre každého zákazníka.

Nové potreby sa majú riešiť štandardným rozšírením produktu a novými UC, nie nekontrolovanými zákazníckymi výnimkami.

## 3. Organizačný model a multi-tenancy

### 3.1 Hierarchia

```text
SaaS Platform
└── Organization (Tenant)
    ├── Facility 1 (napr. DSS Bratislava)
    ├── Facility 2 (napr. DSS Nitra)
    └── Facility 3 (napr. DSS Trnava)
```

- **Organization** je poskytovateľ/organizácia a zároveň hranica tenantovej izolácie dát.
- **Facility** je konkrétne zariadenie alebo prevádzka spravovaná organizáciou.
- Jedna Organization môže spravovať jednu alebo viac Facilities.
- Platforma musí podporovať viacero nezávislých Organizations, hoci prvotné nasadenie môže začínať modelom jednej organizácie s viacerými DSS.
- Budúce typy zariadení majú byť reprezentované ako ďalšie typy Facilities alebo doménové varianty, nie ako samostatné systémy.

### 3.2 Rozsah licencovania

Dohodnutý obchodný smer:

- platforma sa predáva ako jeden ucelený systém;
- každá Facility má vlastnú kombináciu aktivovaných platených modulov;
- obchodný model je základná licencia + voliteľné platené moduly;
- organizácia môže mať centrálne obchodné podmienky a platiť za viacero Facilities;
- modulové oprávnenia a cena sa vyhodnocujú na úrovni Facility.

Odporúčané oddelenie:

- `Module` – katalóg štandardnej funkcionality;
- `FacilityModuleEntitlement` – či má Facility daný modul aktivovaný a v akom období;
- `CommercialAgreement` / `Subscription` – obchodné podmienky, ceny, zľavy a fakturácia.

Licencia nesmie byť natvrdo zakódovaná v doménovej logike modulu. Modul má mať jednotnú implementáciu; entitlement určuje, či ho konkrétna Facility smie používať.

## 4. Používatelia, zamestnanci a prístup

### 4.1 User nie je Employee

Tieto pojmy musia zostať oddelené:

- **User** – identita, ktorá sa prihlasuje do systému.
- **Employee** – HR záznam osoby v rámci konkrétnej organizácie.
- Jedna osoba môže mať Employee aj User záznam, ktoré sú navzájom prepojené.
- Zamestnanec nemusí mať používateľský účet.
- Používateľ nemusí byť zamestnancom (napr. majiteľ, externý účtovník alebo externý spolupracovník).
- Jeden globálny User môže mať prístup do viacerých Organizations; HR záznamy zostávajú viazané na príslušnú organizáciu.

### 4.2 Priradenie k zariadeniam

Systém má podporovať:

- používateľa s prístupom na úrovni celej organizácie;
- používateľa s prístupom do jednej Facility;
- používateľa s prístupom do viacerých Facilities;
- rozdielne roly a oprávnenia podľa Facility;
- zamestnanca pracujúceho vo viacerých zariadeniach, s možnosťou označiť primárne pracovisko.

Pracovné zaradenie nesmie automaticky udeľovať systémové oprávnenia. HR vzťah, pracovné priradenie a prístupové oprávnenie sú samostatné koncepty.

### 4.3 Odporúčaný konceptuálny model

```text
User (globálna prihlasovacia identita)
  └── OrganizationMembership
        └── prístup do Organization
              └── FacilityAccess / FacilityAssignment
                    └── Role + Permissions + Scope

Organization
  └── Employee (HR profil)
        └── Employment / FacilityAssignment
```

Presná kardinalita, názvy entít a to, či sa niektoré väzby zlúčia, sa rozhodne pri doménovom a databázovom dizajne.

### 4.4 Autorizačný princíp

Prístup k operácii má závisieť aspoň od troch samostatných podmienok:

1. používateľ má prístup do príslušnej organizácie a Facility;
2. Facility má aktivovaný požadovaný modul;
3. používateľ má konkrétne oprávnenie na požadovanú operáciu a rozsah dát.

Aktivácia modulu neznamená automatický prístup pre všetkých používateľov zariadenia.

## 5. Klient ako centrálna doménová entita

Produkt je klientsky orientovaný: jadrom je prijímateľ sociálnej služby a procesy jeho starostlivosti. Facility Management podporuje prevádzku zariadenia.

### 5.1 Konceptuálne oddelenie

Predbežný model:

- `Client` – identita klienta v rámci Organization;
- `Admission` / `Stay` – konkrétny pobyt klienta v Facility;
- `ClientRecord` – odborná dokumentácia vytváraná doménovými modulmi;
- každý záznam uchováva pôvod, autora, čas, modul a podľa potreby Facility a Admission.

Jeden klient môže mať v čase viacero pobytov. Ukončenie pobytu nemá zmazať klientsku identitu ani historické záznamy.

### 5.2 Pôvod a prístup k dokumentácii

Dohodnutý smer je kombinovaný model:

- identita klienta je evidovaná v kontexte Organization;
- jednotlivé záznamy majú vlastného pôvodcu a kontext zariadenia/pobytu;
- záznam môže byť všeobecne viazaný na klienta alebo špecificky na Facility/Admission;
- spoločná identita neznamená automatický prístup všetkých zariadení ku všetkým záznamom;
- prístup sa riadi oprávneniami, účelom a ďalšími pravidlami, ktoré treba ešte definovať.

### 5.3 Presun klienta

**Medzi Facilities v rámci jednej Organization – odporúčaný model:**

- zachovať rovnakú identitu `Client`;
- uzavrieť pôvodný `Admission` a vytvoriť nový pre cieľovú Facility;
- zachovať históriu pôvodného pobytu a dokumentácie;
- sprístupniť cieľovej Facility iba tie záznamy, ku ktorým má oprávnený prístup.

**Medzi dvomi Organizations – odporúčaný model:**

- nerobiť iba jednoduchú zmenu `organization_id` na existujúcom zázname;
- použiť kontrolovaný proces `Client Transfer` / export-import;
- cieľová organizácia vytvorí vlastný klientsky záznam a prijme vybranú dokumentáciu;
- prenesené záznamy musia zachovať pôvod, autora, dátumy a informáciu o zdrojovej organizácii;
- právny základ, súhlasy, oprávnenia a rozsah prenosu musia byť potvrdené doménovo a právne.

### 5.4 Rozdielne aktivované moduly pri presune

Licencia modulu nesmie rozhodovať o tom, či historické dáta existujú. Neaktivovaný modul nesmie spôsobiť vymazanie historickej dokumentácie.

Predbežný princíp:

- cieľová Facility môže podľa oprávnenia dostať vybrané historické záznamy v režime čítania, aj keď nemá daný modul aktivovaný;
- vytváranie a plnohodnotná správa nových záznamov cez daný modul vyžaduje príslušný entitlement;
- každý modul definuje podporovaný export/import kontrakt;
- spoločná `Client Transfer Service` koordinuje prenos, ale nepozná internú doménovú logiku jednotlivých modulov.

Tento princíp je architektonický návrh; presné pravidlá prenosu a čítania zostávajú otvorené.

## 6. High-level aplikačná architektúra

### 6.1 Modular Monolith

**Odporúčanie pre prvú fázu: Modular Monolith, nie microservices.**

Jeden backendový codebase bude obsahovať platformové služby aj doménové moduly. Moduly budú mať jasne definované zodpovednosti, aplikačné rozhrania a vlastníctvo dát.

```text
Backend codebase / Docker image: dds_app
├── Platform Core
│   ├── Identity & Access (po výbere Identity Providera)
│   ├── Organizations & Facilities
│   ├── Users & Employees
│   ├── Roles & Permissions
│   ├── Module Entitlements / Subscriptions
│   ├── Audit
│   └── Document Management
│       └── S3 Storage Adapter
│
└── Business domains
    ├── Client Management
    ├── Healthcare
    ├── Social Care
    └── Facility Management
```

**Dôležité vysvetlenie kontajnerov:**

- `dds_app` je názov backendového Docker image / aplikačného balíka, nie samostatný kontajner pre každý modul.
- Všetky uvedené moduly sú súčasťou jedného backendového zdrojového kódu a jedného image.
- ECS môže spustiť viacero kópií API kontajnera podľa potreby.
- Odporúčame mať osobitnú ECS službu pre HTTP API a osobitnú službu pre background worker. Obe môžu používať rovnaký `dds_app` image, iba s iným štartovacím príkazom (`api` alebo `worker`).
- Moduly nie sú samostatné microservices ani samostatné kontajnery.

Oddelenie API a Worker procesu je prevádzkové oddelenie, nie rozdelenie doménového codebase na microservices.

### 6.2 Pravidlá modularity

- Každá doména vlastní svoju business logiku a zodpovedajúce dáta.
- Iný modul nesmie obchádzať verejné rozhranie a priamo meniť interné tabuľky cudzej domény.
- Medzimodulová komunikácia používa definované aplikačné rozhrania alebo doménové udalosti.
- Zdieľané služby (napr. Document Management, Audit, Identity) poskytujú stabilné interné kontrakty.
- Nový modul má byť možné pridať bez zmeny základného multi-tenant, identity a licenčného modelu.

## 7. Navrhovaný technologický stack

| Vrstva | Preferovaný kandidát | Stav / poznámka |
|---|---|---|
| Frontend | React + TypeScript + Vite | Odporúčaný smer pre autentifikovanú business aplikáciu |
| Backend | NestJS + TypeScript | Odporúčaný framework pre modular monolith |
| Runtime | podporovaná Node.js LTS verzia v čase implementácie | Verziu pinovať v projekte; znovu overiť pri štarte developmentu |
| Hlavná databáza | PostgreSQL cez Amazon RDS | Preferovaný transakčný datastore |
| Object storage | Amazon S3 | Dokumenty, prílohy a súbory |
| Backend compute | Amazon ECS na AWS Fargate | Managed kontajnerová prevádzka bez vlastného Kubernetes clusteru |
| Container registry | Amazon ECR | Ukladanie backend Docker image |
| Static frontend delivery | Amazon S3 + CloudFront | Distribúcia buildnutých frontend assetov |
| Load balancing | Application Load Balancer | Vstupný bod API v AWS VPC |
| Secrets | AWS Secrets Manager | Citlivé konfigurácie a credentials |
| Encryption keys | AWS KMS | Správa kľúčov pre podporované šifrovanie |
| Monitoring / logs | Amazon CloudWatch | Logy, metriky a alarmy |
| Cache | Redis / Amazon ElastiCache | Zatiaľ nepovinné; zaviesť pri preukázanej potrebe |
| Message broker | zatiaľ žiadny | Neskôr zvážiť Amazon SQS podľa potreby |
| ORM / data access | Prisma alebo Drizzle | Open Point; vyžaduje technický prototyp |
| Identity Provider | Amazon Cognito alebo Keycloak | Open Point; zatiaľ nevybrané |
| Infrastructure as Code | Terraform alebo AWS CDK | Open Point |

### 7.1 Prečo zatiaľ nie Kubernetes / OpenShift

Tím má na začiatku troch developerov a nechce prevádzkovať vlastné servery. OpenShift je používateľovi známy z pracovných skúseností, ale táto skúsenosť nie je dôvodom vybrať Kubernetes ako platformu.

Pre prvú fázu je vhodnejšie preveriť ECS Fargate: AWS spravuje podkladovú compute kapacitu a tím sa sústredí na aplikáciu a kontajnery. EKS/Kubernetes by priniesli ďalšiu prevádzkovú komplexitu bez zatiaľ potvrdenej potreby.

### 7.2 Frontend hosting

React aplikácia sa zostaví do statických assetov. Tie sa uložia do samostatného S3 bucketu a distribuujú cez CloudFront. Frontend sa teda nemusí prevádzkovať ako backendový aplikačný kontajner.

CloudFront má k S3 originu pristupovať cez Origin Access Control; frontend bucket nemá byť verejne čitateľný priamo.

## 8. AWS deployment architektúra

### 8.1 Navrhované AWS komponenty

- **AWS Region:** európsky región; Frankfurt (`eu-central-1`) je kandidát, nie potvrdené rozhodnutie.
- **VPC:** izolovaná sieť pre aplikačné a databázové workloady.
- **Public subnets:** Application Load Balancer.
- **Private application subnets:** ECS Fargate tasky pre API a Worker.
- **Private database subnets:** Amazon RDS for PostgreSQL.
- **Amazon ECR:** registry s Docker image `dds_app`.
- **S3 frontend bucket + CloudFront:** distribúcia webovej aplikácie.
- **Private S3 documents bucket:** dokumenty a prílohy.
- **Secrets Manager, KMS, CloudWatch:** secrets, šifrovacie kľúče, logy a monitoring.

V produkcii sa má počítať s nasadením do viacerých Availability Zones. Presná dostupnosť, veľkosti, Multi-AZ konfigurácia a recovery ciele závisia od rozpočtu a SLA.

### 8.2 Čo presne je kontajner `dds_app`?

```text
Zdrojový repozitár (napr. Git)
└── backend/
    ├── NestJS application
    ├── Platform Core
    ├── Client Management
    ├── Healthcare
    ├── Social Care
    ├── Facility Management
    ├── Document Management
    └── Worker handlers

Build → Docker image: dds_app → Amazon ECR

ECS Fargate:
├── ECS Service: dds-api
│   ├── Task 1 → container from dds_app image, command: api
│   └── Task 2 → container from dds_app image, command: api
│
└── ECS Service: dds-worker
    └── Task(s) → container from dds_app image, command: worker
```

Počet taskov/replicas je prevádzkové nastavenie. Pri štarte môže stačiť jedna API task replika a jedna Worker replika; produkčné minimum a vysoká dostupnosť sa stanovia podľa SLA. API a Worker môžu byť nasadené nezávisle, ale používajú rovnaký zdrojový kód a typicky rovnaký image tag.

### 8.3 Vstupné a sieťové toky

1. Používateľ otvorí webovú aplikáciu cez CloudFront; statické assety sa načítajú zo S3 frontend bucketu.
2. API požiadavky idú cez HTTPS na Application Load Balancer.
3. ALB smeruje požiadavky do `dds-api` ECS služby v private subnets.
4. API komunikuje s PostgreSQL v private database subnets.
5. API a Worker volajú S3 cez AWS SDK a vlastnú IAM Task Role s minimálnymi potrebnými oprávneniami.
6. Browser môže prenášať samotné dokumenty priamo do/zo S3 pomocou krátkodobých presigned URLs vydaných backendom.
7. Worker číta Outbox z PostgreSQL a spracováva asynchrónne udalosti.
8. Logy a metriky sa posielajú do CloudWatch.

### 8.4 Zjednodušený prevádzkový pohľad

```text
Internet
  ├── CloudFront → private S3 frontend bucket (OAC)
  └── HTTPS → Application Load Balancer
                └── ECS Fargate: dds-api
                      ├── PostgreSQL (RDS)
                      ├── S3 Documents (IAM Task Role)
                      └── Secrets Manager / KMS

                ECS Fargate: dds-worker
                      ├── PostgreSQL Outbox
                      ├── Event Handlers
                      ├── S3 Documents (IAM Task Role)
                      └── CloudWatch

Browser ↔ S3 Documents using short-lived presigned URLs
```

## 9. Databázová architektúra a tenant izolácia

### 9.1 Primárna databáza

Odporúčaný začiatok je jedna managed PostgreSQL databáza (Amazon RDS) pre platformu, nie samostatná databáza pre každú Facility.

Predbežný model je shared database / shared schema s tenant identifikátormi:

- každá tenant-owned entita má povinné `organization_id`;
- entity viazané na konkrétne zariadenie majú aj `facility_id`;
- tenant a facility scope sa kontrolujú v aplikačnej vrstve;
- ako defense-in-depth sa má preveriť PostgreSQL Row-Level Security (RLS).

RLS nie je náhrada aplikačnej autorizácie. Ak sa použije, treba bezpečne nastavovať tenant kontext v transakcii, nepoužívať privilegovaný aplikačný DB účet, správne riešiť connection pooling a oddeliť migrácie od runtime účtu.

Fyzické PostgreSQL schémy podľa modulov vs. jedna schéma s modulovým vlastníctvom tabuliek zostáva otvorené. Logické vlastníctvo dát musí byť v každom prípade jasné.

### 9.2 Object storage

S3 uchováva binárny obsah. PostgreSQL uchováva metadata a referenciu na objekt.

Príklad metadata:

- `document_id`;
- `organization_id`;
- `facility_id` (ak je relevantné);
- `client_id` a `admission_id` (ak je relevantné);
- doménový typ/kategória dokumentu;
- pôvodný názov a MIME type (po validácii);
- `object_key`;
- autor, čas vytvorenia, stav a verzia;
- klasifikácia a pravidlá prístupu.

Object key má byť generovaný systémom a nesmie obsahovať citlivé osobné údaje. S3 bucket bude private, s Block Public Access a šifrovaním. Presné nastavenie KMS, verzovania, retencie a prípadného Object Lock sa rozhodne pri security/compliance dizajne.

## 10. Document Management

Document Management je spoločná platformová schopnosť implementovaná ako modul v `dds_app`, nie samostatný microservice v prvej fáze.

Doménové moduly (Healthcare, Social Care, Facility Management) nevolajú AWS S3 SDK priamo. Volajú interné rozhranie Document Managementu.

### 10.1 Zodpovednosti

- vytváranie a správa metadata dokumentu;
- autorizácia podľa Organization, Facility, klienta, pobytu a oprávnení;
- vydanie krátkodobých presigned upload/download URL;
- potvrdenie a validácia dokončeného uploadu;
- kontrola typu, veľkosti a integrity súboru;
- lifecycle, verzovanie a retencia podľa budúcich pravidiel;
- napojenie na antivírusové/malware skenovanie;
- audit prístupu a zmien.

### 10.2 Upload flow

1. Frontend požiada backend o upload dokumentu.
2. Backend overí identitu, scope organizácie/Facility, oprávnenie a entitlement príslušnej funkcionality.
3. Document Management vytvorí záznam metadata v stave `PENDING_UPLOAD` a vygeneruje bezpečný object key.
4. Backend vráti presigned URL s krátkou platnosťou a obmedzením na konkrétny objekt a metódu.
5. Browser odošle súbor priamo do S3 cez HTTPS.
6. Frontend alebo S3 event oznámi dokončenie; backend overí objekt, veľkosť, checksum a povolený typ.
7. Dokument prejde kontrolou malware/antivírus (ak je zapojená) a až potom do stavu `AVAILABLE`.
8. Až dokument v povolenom stave je dostupný na čítanie cez nový autorizovaný download flow.

Presigned URL je bearer token – ktokoľvek, kto ho získa, ho môže počas platnosti použiť. Preto treba obmedziť platnosť, rozsah, logovanie a opätovné použitie. Presný upload protokol (PUT vs. multipart/POST) vybrať podľa veľkostí súborov a bezpečnostných požiadaviek.

## 11. Event-driven spracovanie

### 11.1 Odporúčaný začiatok

Event-driven prístup áno, ale bez okamžitého zavádzania Kafky alebo RabbitMQ.

- **Domain Events:** typované udalosti vznikajúce pri dôležitých doménových operáciách.
- **Transactional Outbox:** event sa zapíše do tabuľky Outbox v tej istej PostgreSQL transakcii ako doménová zmena.
- **Background Worker:** `dds-worker` číta Outbox a spúšťa asynchrónne handler-y.
- **Idempotencia:** handler musí zvládnuť opakované doručenie udalosti bez duplicitného efektu.
- **Retry a zlyhania:** definovať retry/backoff a stav zlyhania alebo dead-letter mechanizmus.

Príklady udalostí (iba ilustratívne, nie finálny katalóg):

- `ClientAdmitted`;
- `ClientTransferred`;
- `EmployeeAssignedToFacility`;
- `FacilityModuleActivated`;
- `StockItemReceived`;
- `DocumentUploaded` / `DocumentAvailable`.

### 11.2 Čo zatiaľ nezavádzame

- Kafka;
- RabbitMQ;
- Event Sourcing ako primárny model ukladania dát.

Outbox + Worker postačí na prvý architektonický krok. Ak bude neskôr potrebná väčšia nezávislosť workerov, vyššia priepustnosť alebo integrácia viacerých systémov, možno doplniť Amazon SQS (prípadne EventBridge podľa konkrétneho scenára).

Udalosti nie sú audit log. Audit musí byť samostatne navrhnutý tak, aby poskytoval požadovanú stopu používateľských a administratívnych operácií.

## 12. Bezpečnosť, súkromie a audit – základné požiadavky

Systém bude spracúvať osobné, sociálne a potenciálne zdravotné údaje. Bezpečnosť preto musí byť súčasťou architektúry od začiatku.

Základné požiadavky na návrh:

- tenant izolácia na aplikačnej aj databázovej úrovni;
- autorizácia s kontextom Organization, Facility, role a konkrétneho permission;
- žiadny verejný prístup k dokumentačnému S3 bucketu;
- HTTPS pri prenose a šifrovanie dát v pokoji;
- IAM Task Roles namiesto statických AWS credentials v aplikácii;
- Secrets Manager pre citlivé konfigurácie;
- KMS pre správu šifrovacích kľúčov;
- audit prístupu k citlivej dokumentácii a významných zmien;
- zálohovanie a pravidelne testovaná obnova;
- logy nesmú obsahovať heslá, tokeny, presigned URL ani zbytočné citlivé údaje;
- MFA a výber Identity Providera sa doriešia samostatne.

Presné požiadavky na GDPR, zdravotnú dokumentáciu, lehoty uchovávania, prenosy medzi poskytovateľmi, zmluvy a regionálne požiadavky SR/ČR musia byť overené s odborníkmi na právne a bezpečnostné/compliance otázky. Tento dokument nie je právne posúdenie.

## 13. Prevádzka, deployment a observability

Odporúčaný cieľový deployment flow:

1. vývojár odošle zmenu do Git repozitára;
2. CI spustí lint, typecheck, unit/integration testy a bezpečnostné kontroly;
3. buildne frontend a backend Docker image;
4. backend image sa uloží do Amazon ECR;
5. frontend assety sa publikujú do S3;
6. ECS služby sa nasadia na novú verziu image;
7. CloudFront cache sa invaliduje podľa potreby;
8. migrácie databázy sa vykonajú kontrolovaným spôsobom pred/po deployi podľa zvoleného migračného postupu.

Odporúčania:

- Infrastructure as Code od začiatku;
- oddelené prostredia dev/test/staging/prod;
- štruktúrované logy a korelačné ID požiadaviek;
- metriky API, workerov, Outbox backlogu, DB, S3 uploadov a chýb;
- alarmy na dostupnosť, zlyhania a rastúci backlog;
- automatizované zálohy PostgreSQL a testy obnovy;
- definovať RPO/RTO a dostupnostné SLA pred produkčným spustením.

## 14. Tím a vývojový spôsob

Východiská:

- na začiatku 3 developeri: 2 backend, 1 frontend;
- interný vývoj s podporou AI coding nástrojov;
- skúsenosti tímu: TypeScript, React, Python, PHP; skúsenosť s OpenShiftom;
- cloud prevádzka bude pravdepodobne AWS, bez vlastného servera.

Odporúčané engineering pravidlá:

- TypeScript strict mode;
- jasné NestJS moduly a hranice domén;
- OpenAPI kontrakty pre backend API;
- architektonické pravidlá pre importy a prístup k dátam medzi modulmi;
- automatizované testy pre tenant isolation a autorizáciu;
- ADR pre dôležité technické rozhodnutia;
- AI coding agenti musia dodržiavať rovnaké konvencie a nesmú obchádzať doménové rozhrania.

## 15. Open Points – odložené rozhodnutia

Tieto témy zámerne neuzatvárame v tejto fáze.

| ID | Open Point | Prečo je otvorený |
|---|---|---|
| OP-01 | Presný životný cyklus klienta pred prijatím | Treba zmapovať reálny proces DSS; môže ísť o samostatnú funkcionalitu/modul. |
| OP-02 | Detailné UC pre prijatie, pobyt, ukončenie a presun | Doménové workshopy s DSS. |
| OP-03 | Presné pravidlá zdieľania dokumentácie medzi Facilities | Potrebné pravidlá prístupu a účelu spracovania. |
| OP-04 | Prenos klienta medzi Organizations | Právny základ, súhlasy, rozsah dát, zachovanie pôvodu a proces prijatia dát. |
| OP-05 | Prenos dát, ak cieľová Facility nemá príslušný modul | Definovať read-only režim, entitlement a module transfer kontrakty. |
| OP-06 | Finálny katalóg modulov a features | Zámerne odložené do produktového discovery. |
| OP-07 | Presná cenotvorba, balíčky a fakturácia | Obchodný model B je smer, konkrétne ceny a zmluvy nie sú definované. |
| OP-08 | Identity Provider (Cognito vs Keycloak alebo iný) | Treba vybrať podľa MFA, správy identít, prevádzky a integrácií. |
| OP-09 | Prisma vs Drizzle / iný data-access prístup | Vyžaduje prototyp migrácií, transakcií a PostgreSQL RLS. |
| OP-10 | PostgreSQL schémy a konkrétne RLS politiky | Vyžaduje návrh hrozieb, tenant context a connection pooling testy. |
| OP-11 | Frontend auth flow a API session/token model | Závisí od Identity Providera a threat modelu. |
| OP-12 | Event retry, Outbox polling a neskorší SQS | Doriešiť pri konkrétnych asynchrónnych UC. |
| OP-13 | AWS región a dátová rezidencia | Frankfurt je kandidát; potvrdiť podľa zmlúv, compliance a služby. |
| OP-14 | RDS konfigurácia, Multi-AZ, backup retention a RPO/RTO | Závisí od rozpočtu a SLA. |
| OP-15 | Antivírus/malware scanning dokumentov | Vybrať službu a proces karantény. |
| OP-16 | Retencia, verzovanie a prípadný S3 Object Lock | Závisí od právnych a prevádzkových pravidiel dokumentácie. |
| OP-17 | Infrastructure as Code (Terraform vs AWS CDK) | Vybrať podľa tímu a spôsobu správy AWS. |
| OP-18 | Reporting, full-text search a analytika | Nepredimenzovať MVP; neskôr vybrať osobitné úložisko podľa potrieb. |
| OP-19 | Externé integrácie a migrácia existujúcich dát | Potrebná inventarizácia zdrojových systémov a formátov. |
| OP-20 | Česká lokalizácia a legislatívne rozdiely | Pripraviť i18n a oddeliteľné country-specific pravidlá, detail neskôr. |

## 16. Predbežný zoznam architektonických rozhodnutí (ADR)

| ADR | Rozhodnutie / návrh | Stav |
|---|---|---|
| ADR-001 | SaaS platforma s Organization ako tenant a Facility ako podriadené zariadenie | Dohodnutý smer |
| ADR-002 | Aktivácia platených modulov na úrovni Facility | Dohodnutý smer |
| ADR-003 | User a Employee sú samostatné doménové entity | Dohodnutý smer |
| ADR-004 | Používateľ a zamestnanec môžu byť priradení k viacerým Facilities | Dohodnutý smer |
| ADR-005 | Klientsky orientovaný produkt; Client, Admission a Client Records sú samostatné koncepty | Predbežne dohodnutý model |
| ADR-006 | Modular Monolith pre prvú fázu | Odporúčaný návrh |
| ADR-007 | React + TypeScript frontend a NestJS + TypeScript backend | Odporúčaný návrh |
| ADR-008 | PostgreSQL ako hlavná databáza | Odporúčaný návrh |
| ADR-009 | AWS ECS Fargate namiesto vlastného Kubernetes/OpenShift | Odporúčaný návrh |
| ADR-010 | S3 + Document Management ako spoločná platformová schopnosť | Odporúčaný návrh |
| ADR-011 | Transactional Outbox + Worker; bez Kafka/RabbitMQ na začiatku | Odporúčaný návrh |
| ADR-012 | Shared database / shared schema ako východisková multi-tenant stratégia | Odporúčaný návrh, vyžaduje security validation |

---

## 17. Referencie na AWS dokumentáciu

Oficiálne AWS zdroje, ktoré podporujú navrhnuté cloudové vzory:

- [Amazon ECS – Architect your solution](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-configuration.html) – image, task definition, networking a kontajnerové nasadenie.
- [AWS Fargate documentation](https://aws.amazon.com/documentation-overview/fargate/) – managed compute pre kontajnery.
- [Amazon ECS IAM roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-ecs-iam-role-overview.html) – task role pre aplikáciu pristupujúcu napríklad k S3.
- [Amazon RDS concepts](https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/concepts.html) – managed relačná databáza, zálohy a Multi-AZ koncepty.
- [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) – dočasný prístup k objektom bez AWS credentials používateľa.
- [CloudFront Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) – privátny S3 origin pre CloudFront.
- [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) – blokovanie verejného prístupu.

---

## 18. Zhrnutie odporúčaného cieľového riešenia

Pre prvú verziu navrhujeme:

- React + TypeScript SPA;
- jeden NestJS + TypeScript backend codebase ako Modular Monolith;
- jeden backend Docker image `dds_app` obsahujúci platformové a doménové moduly;
- dve ECS runtime služby nad tým istým image: `dds-api` a `dds-worker`;
- AWS ECS Fargate pre prevádzku kontajnerov;
- Amazon RDS PostgreSQL ako hlavná databáza;
- Amazon S3 na dokumenty a prílohy cez spoločný Document Management modul;
- S3 + CloudFront na distribúciu frontendu;
- PostgreSQL Transactional Outbox a Worker pre asynchrónne eventy;
- multi-tenant model `Organization → Facility` s entitlementmi na úrovni Facility;
- bezpečnostnú izoláciu a audit navrhnuté od začiatku.

Tento návrh umožňuje začať s malým tímom bez zbytočnej mikroservisnej a infraštruktúrnej komplexity, ale ponecháva jasné doménové hranice pre budúce rozšírenie.
