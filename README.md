# DSS Platform – High-Level Architecture

**Verzia:** 0.1  
**Stav:** pracovný architektonický baseline  
**Účel:** stručne opísať hlavné komponenty, technológie a komunikačné a dátové princípy platformy.

DSS Platform je multi-tenant SaaS systém pre domovy sociálnych služieb. Prvá verzia je určená pre DSS na Slovensku; architektúra má umožniť ďalšie organizácie a neskoršie rozšírenie na ďalšie typy zariadení.

## Architektonické princípy

- **Organization** je tenant a hranica izolácie dát.
- **Facility** je konkrétne zariadenie v rámci organizácie.
- Jedna organizácia môže spravovať viacero Facilities.
- Moduly/licencie sa aktivujú na úrovni Facility.
- Klient a starostlivosť o klienta sú hlavnou doménou; Facility Management podporuje prevádzku zariadenia.
- Frontend je jedna webová aplikácia. Backend tvoria samostatne nasaditeľné služby.
- Všetky aplikácie a služby budú v jednom **monorepe**, ale každá služba má vlastný build, Docker image a deployment.
- Komunikácia používa REST pre synchronické operácie a event/queue mechanizmy pre asynchrónne spracovanie.

## Legenda diagramov

- **Zelená:** vlastné aplikácie, služby a aplikačný kód.
- **Modrá:** AWS-managed služby a infraštruktúra.
- **Sivá:** používateľ alebo externý aktér.
- **Oranžová:** technológia alebo poskytovateľ, ktorý ešte nebol vybraný.

---

# 1. High-level architektúra

![DSS Platform – High-Level Architecture](diagrams/01-high-level-architecture.svg)

## Komponenty

### Frontend

| Komponent | Technológia | Zodpovednosť |
|---|---|---|
| `dss-web` | React + TypeScript | Jedna webová aplikácia pre používateľov DSS. Obsahuje klientsku, zdravotnú, sociálnu, prevádzkovú a administrátorskú používateľskú oblasť. |
| Build tool | Vite | Lokálny development server a build statických súborov pre produkciu. |
| Routing | TanStack Router | Navigácia a typované URL. |
| Server state | TanStack Query | API komunikácia, cache a synchronizácia dát. |

Frontend beží v prehliadači. Jeho statické súbory sa ukladajú do S3 a používateľom sa distribuujú cez CloudFront. Frontend nekomunikuje priamo s databázou a neobsahuje bezpečnostne rozhodujúcu business logiku.

### Frontend delivery

| Komponent | Technológia | Zodpovednosť |
|---|---|---|
| Frontend assets | Amazon S3 | Ukladanie statických súborov vytvorených frontend buildom. |
| CDN | Amazon CloudFront | Distribúcia frontendových súborov používateľom; S3 bucket zostáva privátny. |

### Identita a autorizácia

| Komponent | Technológia | Zodpovednosť |
|---|---|---|
| Identity Provider | Amazon Cognito alebo Keycloak – **TBD** | Prihlásenie, heslá, MFA, OIDC a vydávanie tokenov. |
| User / Role / Permission Management | `platform-service` + Platform DB | Používateľské účty, členstvá v organizáciách, Facility assignments, roly, permissions a licenčné oprávnenia. |
| Authorization enforcement | Každá backendová služba | Overenie identity, tenant kontextu, prístupu k Facility, aktivácie modulu a konkrétneho permission pri každej chránenej operácii. |

**Authentication** odpovedá na otázku „kto je používateľ?“. **Authorization** odpovedá na otázku „čo smie robiť?“. Identity Provider rieši primárne autentifikáciu. Business roly a oprávnenia spravuje `platform-service`. Frontend môže skryť nedostupné funkcie, ale backend musí prístup vždy overiť.

### API vstup a sieť

| Komponent | Technológia | Zodpovednosť |
|---|---|---|
| API entry point | AWS Application Load Balancer (ALB) | Verejný HTTPS vstupný bod a smerovanie požiadaviek na backendové služby. |
| Private network | Amazon VPC | Sieťová hranica produkčného prostredia. |
| Public subnets | AWS VPC Subnets | Umiestnenie verejného ALB a podľa potreby NAT Gateway. |
| Private app subnets | AWS VPC Subnets | Umiestnenie ECS/Fargate Tasks; backend nie je priamo vystavený internetu. |
| Private DB subnets | AWS VPC Subnets | Umiestnenie RDS databáz bez verejného prístupu. |
| Network rules | AWS Security Groups | Povolenie komunikácie len medzi určenými komponentmi a portmi. |
| Internet egress | Internet Gateway + NAT Gateway podľa potreby | Verejný vstup a kontrolovaný odchod privátnych workloadov do internetu. |

ALB používa HTTPS Listener a pravidlá/Target Groups na smerovanie API požiadaviek. Security Groups obmedzujú prístup napríklad tak, aby databáza prijímala PostgreSQL spojenia iba z povolených backendových služieb.

### Backend a kontajnery

| Komponent | Technológia | Zodpovednosť |
|---|---|---|
| `platform-service` | NestJS + TypeScript + Node.js | Organizácie, Facilities, Tenant Registry, členstvá používateľov, roly, permissions a module entitlements. |
| `client-service` | NestJS + TypeScript + Node.js | Klientska identita v rámci organizácie, pobyty a história klienta. |
| `x-service` | NestJS + TypeScript + Node.js | Zástupný názov pre ďalšie samostatné doménové služby, napr. Healthcare, Social Care alebo Facility Management. Každá významná doména môže mať vlastnú službu. |
| Container registry | Amazon ECR | Ukladanie Docker images jednotlivých služieb. |
| Orchestration | Amazon ECS | Riadenie ECS Services, Task Definitions, Tasks a deploymentov. |
| Compute | AWS Fargate | Výpočtová kapacita pre kontajnery bez potreby spravovať EC2 worker nodes. |
| Service discovery / internal networking | ECS Service Connect | Privátne pomenovanie a komunikácia medzi ECS službami. |

Každá backendová služba má vlastný source code, API, testy, Dockerfile, Docker image a samostatný release/deployment. `x-service` je iba zástupný názov; neznamená, že všetky budúce domény musia byť v jednej službe.

**ECS pojmy:**

- **ECS Cluster:** logické zoskupenie ECS workloadov.
- **Task Definition:** špecifikácia image, CPU/RAM, portov, environment variables, secrets a ďalších nastavení.
- **Task:** bežiaca inštancia Task Definition.
- **ECS Service:** udržiava požadovaný počet Tasks a riadi ich deployment.
- **Fargate:** compute engine, na ktorom Tasks bežia; nie je to orchestrátor.

API proces a event consumer/worker môžu používať rovnaký Docker image, ale bežať ako samostatné ECS Services/Tasks a škálovať sa nezávisle.

### Databázy a dokumenty

| Komponent | Technológia | Zodpovednosť |
|---|---|---|
| Platform DB | PostgreSQL | Globálny katalóg organizácií, databázové mapovanie, používateľské vzťahy, roly, permissions a entitlements. |
| Organization DB | PostgreSQL – samostatná databáza pre každú organizáciu | Všetky doménové dáta jednej organizácie. Viac organizácií môže spočiatku zdieľať RDS server/cluster. |
| Database hosting | Amazon RDS for PostgreSQL | Spravovaná PostgreSQL infraštruktúra; Multi-AZ podľa požiadaviek na dostupnosť. |
| Document storage | Amazon S3 | Privátne úložisko PDF, skenov, príloh a ďalších binárnych súborov. |
| Document Management | Aplikačná služba/komponent – hranica **TBD** | Spoločný spôsob uploadu/downloadu, správa metadát, prístupov a životného cyklu dokumentov. |

Document Management bude abstrakciou nad úložiskom. Doménové služby nemajú byť priamo previazané na AWS S3 SDK. S3 uchováva obsah súborov; PostgreSQL uchováva metadata a referencie na objekty. Presné vlastníctvo metadát a rozhodnutie, či bude Document Management samostatnou microservice, zostáva otvorené.

### Ďalšie AWS služby

| Komponent | Technológia | Zodpovednosť |
|---|---|---|
| Secrets | AWS Secrets Manager | Ukladanie databázových credentials, API secrets a ďalších citlivých konfigurácií. |
| Logs / metrics / alarms | Amazon CloudWatch | Logy, metriky a alarmy pre ECS, RDS, ALB a ďalšie AWS služby. |
| Instrumentation | OpenTelemetry | Štandardizovaná instrumentácia a distributed tracing naprieč službami. |

---

# 2. Event a command komunikácia

![DSS Platform – Event and Command Communication](diagrams/02-event-and-command-communication.svg)

## Komponenty a tok správ

| Komponent | Technológia | Zodpovednosť |
|---|---|---|
| REST API | NestJS HTTP API | Synchronické požiadavky, pri ktorých volajúca služba potrebuje okamžitú odpoveď. |
| Domain event publisher | Kód v príslušnej službe | Publikuje udalosť, že sa v doméne niečo stalo. |
| Transactional Outbox | PostgreSQL tabuľka + publisher proces | Uloží business zmenu a outbox event v jednej databázovej transakcii; publisher následne doručí event do EventBridge. |
| Event Bus | Amazon EventBridge custom bus | Prijíma a routuje doménové udalosti podľa pravidiel. |
| Event rules | Amazon EventBridge Rules | Filtrujú udalosti podľa `source`, `detail-type` a ďalších polí a vyberajú cieľ. |
| Consumer queues | Amazon SQS | Samostatná durable queue pre každého konzumenta, ktorý potrebuje nezávisle spracovať udalosť. |
| Command queues | Amazon SQS | Asynchrónne príkazy adresované konkrétnej službe. |
| Consumer | Worker proces v príslušnej službe | Načíta správu, vykoná business logiku a potvrdí spracovanie až po úspešnom commite. |
| Dead Letter Queue (DLQ) | Amazon SQS | Uchová správy, ktoré sa opakovane nepodarilo spracovať. EventBridge môže mať vlastnú DLQ pre zlyhané doručenie cieľu. |

## Event vs. Command

- **Event** opisuje niečo, čo sa už stalo: napr. `MedicationRegimenCreated`, `ClientTransferred`, `StockItemReceived`.
- **Command** žiada konkrétnu službu, aby vykonala akciu: napr. `CreatePurchaseOrder`, `GenerateMonthlyReport`.
- **REST** použijeme pre synchronické commands/queries, keď potrebujeme okamžitú odpoveď.
- **EventBridge** používame primárne na distribúciu doménových udalostí.
- **SQS** používame na asynchrónne spracovanie a adresované commandy.

Pri broadcast scenári dostane každá konzumná služba vlastnú SQS queue. Jedna spoločná queue nie je broadcast – správy v nej si rozdeľujú konzumenti.

## Príklad: nový liekový režim

1. Healthcare Service uloží nový liekový režim a záznam do Outbox tabuľky v jednej PostgreSQL transakcii.
2. Outbox Publisher prečíta neodoslaný event a publikuje `MedicationRegimenCreated` do EventBridge.
3. EventBridge Rule doručí udalosť napríklad do `stock-events-queue` a prípadne aj do ďalšej konzumentskej queue.
4. Facility/Stock Service spracuje udalosť a aktualizuje predikciu spotreby alebo vytvorí návrh objednávky.
5. Skutočný skladový pohyb sa zaznamená až pri reálnom príjme/výdaji materiálu. Vytvorenie liekového režimu automaticky neznamená fyzický odpočet zo skladu.

## Spoľahlivosť a bezpečnosť správ

- **Outbox:** predchádza strate udalosti medzi databázovým commitom a publikovaním do externého messaging systému.
- **At-least-once delivery:** SQS Standard môže doručiť správu opakovane; konzumenti musia byť idempotentní.
- **Idempotency:** každá udalosť má unikátne `eventId`; konzument eviduje spracované udalosti a zabráni duplicitnej business operácii.
- **DLQ:** oddelí správy s opakovaným zlyhaním na diagnostiku a kontrolované opätovné spracovanie.
- **Event contract:** správy majú obsahovať minimálne `eventId`, `eventType`, `schemaVersion`, `organizationId`, podľa potreby `facilityId`, `occurredAt` a `correlationId`.
- **Data minimization:** do eventov neposielame celé zdravotné záznamy, diagnózy ani zbytočné osobné údaje. Prenášame len identifikátory a minimálne metadata potrebné na spracovanie.

Odporúčaný smer je jeden EventBridge custom bus na prostredie a samostatné SQS queues pre konzumentov. Kafka zatiaľ nie je potrebná; RabbitMQ zostáva alternatívou, ak by bola neskôr prioritou prenositeľná brokerová platforma mimo AWS.

---

# 3. Databázová architektúra

![DSS Platform – Database Architecture](diagrams/03-database-architecture.svg)

## Komponenty

| Komponent | Technológia | Zodpovednosť |
|---|---|---|
| `platform_db` | PostgreSQL | Organizácie, Facilities, Tenant Registry, mapovanie organizácie na databázu, používateľské členstvá, roly, permissions a module entitlements. |
| `org_<id>_db` | PostgreSQL | Samostatná databáza pre každú organizáciu; obsahuje doménové dáta všetkých jej modulov. |
| Service-owned schema | PostgreSQL schema | Logické oddelenie tabuliek podľa vlastníctva služby, napr. `client_schema`, `healthcare_schema`, `social_schema`, `facility_schema`. |
| Tenant DB Resolver | Aplikačný komponent / shared infrastructure package – detail TBD | Na základe overeného `organizationId` vyberie správnu Organization DB a príslušné DB credentials. |
| Database migrations | Migračný nástroj – TBD | Verzované migrácie vlastnených schém aplikované na každú Organization DB. |
| Document object storage | Amazon S3 | Binárny obsah dokumentov; metadata a object references sú v PostgreSQL. |

## Rozhodnutý dátový model

- **Database per Organization:** každá organizácia má vlastnú PostgreSQL databázu.
- **Nie database per service:** všetky doménové služby jednej organizácie používajú tú istú Organization DB, ale každá služba vlastní vlastné schémy/tabuľky.
- **Platform DB:** oddelená databáza pre globálne údaje a tenant routing.
- **RDS topology:** spočiatku môže viac Organization DB a Platform DB bežať na spoločnej RDS inštancii/clusteri. Väčšiu organizáciu možno neskôr presunúť na dedikovanú inštanciu/cluster.
- **Service data ownership:** služba číta a zapisuje iba svoje vlastné schémy. Iná služba používa API alebo eventy, nie priame SQL zásahy do cudzej schémy.
- **Tenant routing:** každé request/event spracovanie musí mať overený tenant kontext. Konzument nesmie dôverovať neoverenému `organizationId` z payloadu.

Tento model predstavuje kompromis medzi izoláciou organizácií a prevádzkovou jednoduchosťou. Nie je to úplne izolovaný database-per-microservice model. Detailný spôsob zdieľania connection poolov, credentials a migrácií treba uzavrieť v samostatných ADR.

---

# 4. Technologické voľby a alternatívy

## Frontend

| Rozhodnutie | Preferencia | Alternatívy a rozdiel |
|---|---|---|
| UI framework | **React + TypeScript** | Vue je progresívny framework s kompaktným modelom; Angular je plnohodnotný framework s výraznejšími konvenciami a vstavanými nástrojmi. Všetky tri možnosti sú validné; preferujeme React vzhľadom na ekosystém a dostupné skúsenosti. |
| Build/dev tool | **Vite** | Vite je build tool/dev server, nie alternatíva k React/Vue/Angular. Angular používa Angular CLI/build systém. Next.js je React framework s SSR/server funkciami, nie iba build tool. |
| Routing | **TanStack Router** | React Router je rozšírená alternatíva. |
| Server state | **TanStack Query** | Alternatívy zahŕňajú SWR alebo vlastné riešenie; TanStack Query je preferované pre cache a synchronizáciu serverových dát. |
| Mobile – budúcnosť | TBD | React Native/Expo umožňuje zostať v React/TypeScript ekosystéme; Flutter používa Dart. Mobil a NFC nie sú súčasťou aktuálneho MVP. |

## Backend

| Rozhodnutie | Preferencia | Alternatívy a rozdiel |
|---|---|---|
| Jazyk | **TypeScript** | Java/Kotlin alebo Python sú možné, ale znamenali by ďalší jazykový ekosystém pre tím. |
| Runtime | **Node.js LTS** | Bun je alternatívny JavaScript/TypeScript runtime a toolkit s vlastným package managerom, test runnerom a bundlerom. Pred produkčným použitím treba otestovať kompatibilitu NestJS, ORM a AWS SDK. Bun nie je framework. |
| Backend framework | **NestJS** | Hono je ľahký HTTP framework s menším množstvom predpísanej štruktúry; NestJS poskytuje moduly, dependency injection, guards a konvencie vhodné pre väčšie doménové služby. |
| Ďalšia alternatíva | — | Quarkus je Java framework orientovaný na cloud-native aplikácie; znamenal by prechod na Java ekosystém. |
| API | **REST + OpenAPI** | gRPC možno zvážiť pre špecifické interné scenáre; nie je základným štandardom MVP. |

**Odporúčanie:** Node.js LTS + NestJS + TypeScript pre všetky backendové služby. Bun/Hono nevyberať iba na základe benchmarku; dôležitejšie sú kompatibilita, konzistentnosť a udržateľnosť vývoja.

## Monorepo

Monorepo je spôsob organizácie zdrojového kódu, nie monolitický runtime. Každá aplikácia má vlastný build, testy a deployment.

```text
dss-platform/
├── apps/
│   ├── dss-web/
│   ├── platform-service/
│   ├── client-service/
│   └── x-service/                 # ďalšie doménové služby
├── packages/
│   ├── api-contracts/
│   ├── event-contracts/
│   └── shared-tooling/
├── infrastructure/
│   └── aws/
└── docs/
    └── architecture/
```

Workspace/build nástroj (napr. pnpm workspaces, Turborepo alebo Nx) zostáva otvorený. Shared packages majú obsahovať kontrakty a skutočne spoločné technické veci, nie zdieľanú business logiku, ktorá by služby príliš previa­zala.

---

# 5. Otvorené rozhodnutia (ADR backlog)

1. **Identity Provider:** Amazon Cognito vs. Keycloak.
2. **ORM/data access:** Prisma vs. Drizzle alebo iná možnosť; overiť migrácie, transakcie a prácu s viacerými databázami.
3. **RDS topology:** jedna spoločná RDS infraštruktúra s viacerými Organization DB, Multi-AZ, connection pooling a možnosť dedikovanej inštancie.
4. **Tenant DB Resolver:** spôsob bezpečného získania DB mappingu, credentials, cache a connection lifecycle.
5. **Document Management:** samostatná microservice alebo spoločná platformová schopnosť; vlastníctvo metadát a budúce customer-hosted storage.
6. **Messaging:** konkrétne EventBridge rules, SQS queue typy, retry, visibility timeout, DLQ a verzovanie event contracts.
7. **CI/CD:** nástroj a stratégia nezávislých deploymentov z monorepa.
8. **Security / operations:** audit, retention, zálohovanie, disaster recovery, monitoring a ochrana citlivých dát.
9. **Hybridný model v budúcnosti:** cloudová aplikácia + customer-hosted PostgreSQL DB; privátne VPN spojenie, kompatibilné verzie PostgreSQL, migrácie a zodpovednosť za zálohy. Nie je to požiadavka MVP.

---

## Poznámka k stavu dokumentu

Tento dokument je **high-level architektonický baseline**, nie finálny low-level design. Potvrdené princípy sú oddelené od technológií a detailov, ktoré treba ešte overiť prototypom alebo ADR. Zmeny architektúry a významné rozhodnutia sa majú zaznamenávať v `docs/architecture/adr/`.
