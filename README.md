# DSS Platform – High-Level Architecture

**Verzia:** 1.0  
**Stav:** pracovný architektonický baseline  
**Účel:** stručný spoločný prehľad produktu, komponentov, technológií a otvorených rozhodnutí.

---

## 1. Produkt a architektonický smer

DSS Platform je multi-tenant SaaS systém pre domovy sociálnych služieb na Slovensku, s možnosťou budúceho rozšírenia do Českej republiky a ďalších typov zariadení.

- **Organization** je tenant a bezpečnostná hranica dát.
- **Facility** je konkrétne zariadenie prevádzkované organizáciou.
- Jedna organizácia môže mať viacero zariadení.
- Moduly/licencie sa aktivujú na úrovni Facility.
- Hlavnou doménou je klient a starostlivosť o klienta; podpornou oblasťou je prevádzka zariadenia.
- Prvá verzia je zameraná na DSS. Ďalšie typy zariadení sú budúce rozšírenie.

**Aplikačný štýl:** samostatne nasaditeľné microservices, jeden frontend a spoločné AWS-managed služby. Všetky aplikácie a služby budú v jednom **monorepe**, ale každá backendová služba bude mať vlastný zdrojový kód, API, Docker image a deployment.

## 2. High-level architektúra

```mermaid
flowchart LR
    USER["User / Browser"]
    WEB["dss-web\nReact + TypeScript"]
    CF["CloudFront"]
    S3WEB[("S3 – frontend assets")]
    IDP["Identity Provider\nCognito / Keycloak – TBD"]
    ALB["Application Load Balancer"]

    subgraph AWS["AWS Cloud – Frankfurt candidate"]
      subgraph VPC["DSS Production VPC"]
        subgraph APP["Private App Subnets – ECS Fargate"]
          PLATFORM["platform-service\nNestJS"]
          CLIENT["client-service\nNestJS"]
          X["x-service(s)\nNestJS"]
          SC["ECS Service Connect"]
          PLATFORM <-->|"Internal REST"| SC
          CLIENT <-->|"Internal REST"| SC
          X <-->|"Internal REST"| SC
        end
        RDS[("RDS PostgreSQL\nplatform_db + org databases")]
      end
      EB["EventBridge – domain event bus"]
      SQS["SQS – consumer / command queues"]
      DLQ["SQS Dead Letter Queues"]
      S3DOC[("Private S3 – documents")]
      ECR[("Amazon ECR – container images")]
      CW["CloudWatch / OpenTelemetry"]
    end

    USER -->|"Load app"| CF
    S3WEB --> CF
    USER -->|"OIDC login"| IDP
    IDP -->|"OIDC tokens"| WEB
    WEB -->|"REST + access token"| ALB
    ALB --> PLATFORM
    ALB --> CLIENT
    ALB --> X
    PLATFORM --> RDS
    CLIENT --> RDS
    X --> RDS
    CLIENT -.->|"Outbox publisher"| EB
    X -.->|"Outbox publisher"| EB
    PLATFORM -.->|"Outbox publisher"| EB
    EB --> SQS
    SQS --> CLIENT
    SQS --> X
    SQS -.-> DLQ
    X --> S3DOC
    ECR -.->|"Deploy images"| APP
    PLATFORM -.-> CW
    CLIENT -.-> CW
    X -.-> CW
```

**Farby pri kreslení diagramov:** zelená = vlastná aplikácia/kód; modrá = AWS-managed service; sivá = používateľ alebo externý systém.

## 3. Frontend

| Komponent | Navrhovaná technológia | Úloha |
|---|---|---|
| `dss-web` | React + TypeScript | Jedna webová aplikácia pre všetky funkčné oblasti DSS. |
| Dev server/build | Vite | Lokálny vývoj a build statických súborov pre produkciu. |
| Routing | TanStack Router | Typované URL a navigácia. |
| Server state | TanStack Query | API komunikácia, cache a synchronizácia dát. |
| Frontend hosting | S3 + CloudFront | Ukladanie a distribúcia statických súborov. |

### Frontend alternatívy

- **React:** flexibilná UI knižnica s veľkým ekosystémom. Vyžaduje výber doplnkov pre routing, server state a ďalšie potreby. Je preferovaná voľba pre DSS.
- **Vue:** progresívny framework s integrovaným modelom komponentov a reaktivity; plnohodnotná alternatíva k Reactu.
- **Angular:** komplexný framework s výraznejšími konvenciami a vstavanými riešeniami. Vhodný pre veľké štandardizované aplikácie, ale znamená iný ekosystém a učenie.
- **Vite:** build tool a development server, nie alternatíva k Reactu, Vue alebo Angularu. Používa sa s Reactom alebo Vue; Angular má vlastný CLI/build systém.
- **Next.js:** React framework s podporou SSR a serverových funkcií. Nie je priamou náhradou Vite; pre autentifikovanú internú business SPA zatiaľ nie je nevyhnutný.
- **TanStack Start:** možnosť, ak bude neskôr potrebné SSR/serverové vykresľovanie v TanStack ekosystéme. Pre prvú SPA nie je nutný.

**Odporúčanie:** React + TypeScript + Vite + TanStack Router + TanStack Query. Používateľské rozhranie bude jedna aplikácia; prístup k obrazovkám sa bude riadiť oprávneniami a aktivovanými modulmi. Frontendové skrytie funkcie nie je bezpečnostná kontrola – autorizáciu vždy vykoná backend.

### Mobilná aplikácia

Mobilná aplikácia nie je súčasťou aktuálneho MVP. Neskôr možno preveriť React Native (zdieľanie časti React/TypeScript know-how) alebo Flutter. NFC podpora a cieľové zariadenia treba overiť samostatne.

## 4. Backend a microservices

| Služba | Zodpovednosť |
|---|---|
| `platform-service` | Organization, Facility, Tenant Registry, členstvá používateľov, roly, permissions a module entitlements. |
| `client-service` | Identita klienta v rámci organizácie, pobyty a história klienta. |
| `x-service` | Zástupný názov pre ďalšie samostatné doménové služby, napr. Healthcare, Social Care alebo Facility Management. Každá významná doména môže mať vlastnú službu. |

Každá služba má vlastný source code, API, testy, Dockerfile, Docker image a nezávislý release/deployment. Frontend komunikuje s backendom cez REST. Služby medzi sebou používajú REST pri potrebe okamžitej odpovede a udalosti/fronty pri asynchrónnej komunikácii.

### Backend technológie

| Oblasť | Preferovaná technológia | Alternatívy / poznámka |
|---|---|---|
| Jazyk | TypeScript | Java/Kotlin alebo Python by znamenali ďalší jazykový ekosystém. |
| Runtime | Node.js – podporovaná LTS verzia | Bun; Deno je ďalšia alternatíva, ale nie je aktuálnou preferenciou. |
| Backend framework | NestJS | Hono, Fastify alebo Express. |
| HTTP server adapter | NestJS default (Express) alebo Fastify adapter | Vybrať po jednoduchom benchmarku a prototypovaní, nie podľa marketingových benchmarkov. |
| API štýl | REST + OpenAPI | gRPC možno zvážiť pre konkrétne interné prípady, nie ako východiskový štandard. |

### Node.js vs. Bun

- **Node.js:** vyzretý runtime s rozsiahlym ekosystémom a predvídateľnou kompatibilitou. Odporúčanie pre produkčné NestJS služby; zvoliť podporovanú Active/Maintenance LTS verziu.
- **Bun:** all-in-one toolkit – runtime, package manager, test runner a bundler. Je rýchly a kompatibilita s Node.js sa zlepšuje, ale pred produkčným použitím treba otestovať NestJS, ORM, AWS SDK a všetky kritické závislosti.
- Bun nie je backend framework. Je alternatívou k Node.js runtime a nástrojom okolo JavaScript/TypeScript vývoja.

**Odporúčanie:** Node.js LTS + NestJS. Bun zatiaľ nepoužívať ako produkčný runtime; prípadne neskôr vyhodnotiť ako vývojový nástroj po testoch kompatibility.

### NestJS vs. Hono

- **NestJS:** štruktúrovaný framework s modulmi, dependency injection, guards, pipes, interceptors a konvenciami. Vhodný pre viacero tímovo vyvíjaných business služieb.
- **Hono:** ľahký framework orientovaný na HTTP handlers a middleware. Poskytuje viac voľnosti, ale viac architektonických rozhodnutí a konvencií musíme zaviesť sami.
- **Fastify/Express:** HTTP frameworky; môžu byť použité priamo alebo ako adapter pod NestJS.

**Odporúčanie:** NestJS pre všetky backend služby, aby mali jednotnú štruktúru a spôsob vývoja.

## 5. Identita, roly a oprávnenia

| Komponent | Preferovaná technológia | Úloha |
|---|---|---|
| Identity Provider | AWS Cognito alebo Keycloak – otvorené rozhodnutie | Login, heslá, MFA, OIDC a tokeny. |
| Authorization source of truth | `platform-service` + Platform DB | Organizácie, členstvá, Facility assignments, roly, permissions a licencie modulov. |
| Enforcement | Každá backend service | Overenie identity, tenant kontextu, Facility prístupu, entitlementu a permission pri každej chránenej operácii. |

Authentication = kto je používateľ. Authorization = čo môže používateľ robiť. Cognito/Keycloak rieši primárne autentifikáciu; business roly a oprávnenia spravuje platforma. Frontend môže skryť nedostupné funkcie, ale backend musí prístup vždy overiť.

## 6. Databázy a dokumenty

| Komponent | Technológia | Úloha |
|---|---|---|
| Platform DB | PostgreSQL | Globálny katalóg organizácií, databázové mapovanie, používateľské vzťahy, roly, permissions a entitlements. |
| Organization DB | PostgreSQL – samostatná databáza pre každú organizáciu | Všetky doménové dáta jednej organizácie. Viac organizácií môže spočiatku zdieľať RDS server/cluster. |
| Database hosting | Amazon RDS for PostgreSQL | Spravovaná PostgreSQL infraštruktúra; Multi-AZ podľa požiadaviek na dostupnosť. |
| Object storage | Amazon S3 | Privátne úložisko dokumentov a príloh. |
| Document Management | Aplikačná služba/komponent – hranica ešte otvorená | Riadi metadata, upload/download, prístup a životný cyklus dokumentov; doménové služby nemajú byť priamo previazané na S3 SDK. |

V každej Organization DB budú tabuľky viacerých domén, ale logicky oddelené do schém vlastnených príslušnými službami, napr. `client_schema`, `healthcare_schema`, `social_schema`, `facility_schema`. Každá služba smie zapisovať iba do vlastných dátových štruktúr. Iné služby používajú API alebo eventy, nie priame SQL zásahy do cudzej schémy.

**Poznámka:** toto je kompromis „database per organization + service-owned schemas“, nie úplne izolovaný „database per microservice“. Je potrebné ho dôsledne preskúšať pri návrhu transakcií a migrácií.

## 7. AWS hosting a networking

| Komponent | Technológia | Úloha |
|---|---|---|
| Container registry | Amazon ECR | Ukladanie Docker images. |
| Container orchestration | Amazon ECS | Riadenie služieb, Task Definitions, Tasks a deploymentov. |
| Compute | AWS Fargate | Behanie kontajnerov bez správy EC2 worker nodes. |
| Load balancing | Application Load Balancer (ALB) | Verejný HTTPS vstup a smerovanie API požiadaviek. |
| Internal service discovery | ECS Service Connect | Privátne pomenovanie a komunikácia medzi ECS službami. |
| Network | Amazon VPC | Sieťová hranica produkčného prostredia. |
| Network segmentation | Public/Private Subnets | ALB vo verejných subnetoch; ECS Tasks a RDS v privátnych subnetoch. |
| Network firewall | Security Groups | Povolenie komunikácie len medzi určenými komponentmi a portami. |
| Internet egress | Internet Gateway + NAT Gateway podľa potreby | Verejný vstup a kontrolovaný odchod do internetu. |
| Secrets | AWS Secrets Manager | Ukladanie DB credentials, API secrets a ďalších tajomstiev. |
| Static frontend | S3 + CloudFront | Hosting a distribúcia `dss-web`. |

**Región:** Frankfurt (`eu-central-1`) je kandidát, nie definitívne rozhodnutie.  
**Availability Zones:** návrh počíta s dvoma AZ pre produkčnú dostupnosť.

### ECS pojmy

- **ECS Cluster:** logické zoskupenie ECS workloadov.
- **Task Definition:** špecifikácia image, CPU/RAM, portov, environment a secrets.
- **Task:** bežiaca inštancia Task Definition.
- **ECS Service:** udržiava požadovaný počet Tasks a riadi deployment.
- **Fargate:** výpočtové prostredie, ktoré spravuje AWS; nie je to orchestrátor.

Každá backendová služba bude mať vlastnú ECS Service a Task Definition. API proces a event consumer/worker môžu používať rovnaký image, ale bežať ako samostatné ECS služby/Tasks.

## 8. Synchronous a asynchronous komunikácia

| Mechanizmus | Technológia | Použitie |
|---|---|---|
| Synchronous commands/queries | REST API | Potrebujeme okamžitú odpoveď konkrétnej služby. |
| Domain events | Amazon EventBridge | Oznámenie, že sa niečo stalo; routing viacerým konzumentom. |
| Async commands / work queues | Amazon SQS | Zadanie úlohy konkrétnemu konzumentovi na neskoršie spracovanie. |
| Reliable event publishing | Transactional Outbox | Doménový zápis a outbox event sa uložia v jednej databázovej transakcii; publisher doručuje event do EventBridge. |
| Failed message handling | SQS DLQ a podľa potreby EventBridge delivery DLQ | Izolácia správ, ktoré sa nepodarilo doručiť alebo spracovať. |

Preferovaný model je jeden spoločný EventBridge bus na prostredie, pravidlá pre routing a samostatná SQS queue pre každého konzumenta. Jedna queue nie je broadcast – ak dve služby potrebujú rovnaký event, dostanú vlastné queue.

Eventy opisujú skutočnosť (`MedicationRegimenCreated`). Commands žiadajú vykonanie akcie (`CreatePurchaseOrder`). Synchronické commands idú cez REST; asynchrónne commands môžu ísť priamo do SQS queue cieľovej služby. EventBridge používame primárne na distribúciu eventov.

Všetky správy majú obsahovať minimálny potrebný kontext, najmä `eventId`, `schemaVersion`, `organizationId` a podľa potreby `facilityId`, `correlationId` a identifikátor doménovej entity. Konzumenti musia byť idempotentní, pretože správa sa môže doručiť opakovane. Do eventov sa nemajú dávať celé zdravotné záznamy ani zbytočné osobné údaje.

## 9. Monitoring a logging

| Komponent | Technológia | Úloha |
|---|---|---|
| Infrastructure/app logs | Amazon CloudWatch Logs | Zber aplikačných a AWS logov. |
| Metrics and alarms | Amazon CloudWatch | Monitoring ECS, RDS, ALB, SQS a alarmy. |
| Tracing/instrumentation | OpenTelemetry | Korelácia požiadaviek a volaní medzi službami. |
| Pokročilé vyhľadávanie logov | Better Stack alebo Amazon OpenSearch – otvorené | Pridať iba ak CloudWatch nestačí. |

Do logov a telemetrie nesmú ísť heslá, tokeny, diagnózy, liečebné záznamy ani zbytočné osobné údaje klientov.

## 10. Monorepo – orientačná štruktúra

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
│   └── shared-tooling/            # len skutočne spoločné technické veci
├── infrastructure/
│   └── aws/
└── docs/
    ├── architecture/
    └── adr/
```

Každá aplikácia má vlastný build, testy, Dockerfile (backend), image a deployment. Monorepo je spôsob organizácie kódu; neznamená spoločný runtime ani monolitický deployment. Konkrétny workspace/build nástroj (napr. pnpm workspaces, Turborepo alebo Nx) je otvorený.

## 11. Budúci hybridný model

On-premise nie je požiadavka MVP. Budúci preferovaný scenár je **cloud application + customer-hosted database**: aplikačné kontajnery ostanú v našom AWS, PostgreSQL databáza organizácie môže bežať v súkromnej infraštruktúre zákazníka. Vyžadovalo by to privátne sieťové spojenie (napr. VPN), podporovanú PostgreSQL verziu, definovaný model zálohovania, monitoringu, migrácií a dostupnosti. Umiestnenie dokumentov/S3 v tomto scenári zostáva otvorené.

## 12. Otvorené rozhodnutia (ADR backlog)

1. Cognito vs. Keycloak – Identity Provider.
2. ORM/data access – Prisma vs. Drizzle (alebo iná možnosť); overiť migrácie, transakcie a prácu s viacerými databázami.
3. Presný deployment model DB: jedna RDS infraštruktúra s viacerými Organization DB, Multi-AZ, connection pooling a možnosť dedikovanej inštancie.
4. Dokumenty: samostatný `document-service` alebo spoločná platformová schopnosť; storage model a budúce customer-hosted storage.
5. EventBridge/SQS – konkrétne queue, retry, visibility timeout, DLQ a event contracts.
6. CI/CD nástroj a stratégia nezávislých deploymentov z monorepa.
7. Bezpečnostný model, audit, retention, zálohovanie a disaster recovery.
8. Mobilná aplikácia a NFC podpora – mimo aktuálneho rozsahu.
9. Región a finálna AWS topológia/cena.

## 13. Zdroje a oficiálna dokumentácia

- [React](https://react.dev/learn) · [Vue](https://vuejs.org/guide/introduction) · [Angular](https://angular.dev/overview)
- [Vite](https://vite.dev/guide/) · [TanStack Router](https://tanstack.com/router/latest/docs/overview) · [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview)
- [Node.js releases](https://nodejs.org/en/about/previous-releases) · [Bun](https://bun.com/docs) · [Bun Node.js compatibility](https://bun.com/docs/runtime/nodejs-compat)
- [NestJS](https://docs.nestjs.com/) · [NestJS modules](https://docs.nestjs.com/modules) · [Hono](https://hono.dev/docs/)
- [Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) · [AWS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/) · [Amazon S3](https://aws.amazon.com/s3/)
- [Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html) · [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)

---

**Poznámka:** Tento dokument zachytáva aktuálny high-level návrh, nie finálnu bezpečnostnú, dátovú ani prevádzkovú špecifikáciu. Technológie označené ako otvorené sa nemajú považovať za definitívne vybrané.
