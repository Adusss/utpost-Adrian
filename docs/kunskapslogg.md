# Kunskapslogg - Adrian

**Cloud, CI/CD och arbetsmetodik + Avancerad fullstackutveckling**  
**Kursperiod:** Vecka 38-51, 2026

## Sammanfattningstabell

| **Kursmål** | **Post i vecka** | **Var det syns i mitt arbete** | **Siktar på VG** |
|---|:---:|---|:---:|
| Fullstack 4 | 38 | Portering av delar av Utpost från React till Vue, bland annat Tours och HomeView. PR #48 och #88. | - |
| Fullstack 5 | 39 | Vue Router och arbetet med projektets routing. PR #29. | - |
| Cloud 3 | 39 | CI med GitHub Actions och workflow-filen `.github/workflows/ci.yml`. PR #36. | - |
| Fullstack 3 | 40 | TypeScript och gemensamma typer i projektet. PR #50 och #51. | - |
| Cloud 5 | 40 | Typkontroll och dokumentation av projektets kvalitetskontroller. PR #76. | - |
| Cloud 6 | 40 | Komponenttester i Vue, bland annat tester för GuideView. PR #55. | - |
| Fullstack 1 | 41 | Migrering av tour-loggar från PostgreSQL till MongoDB. PR #128 och det fortsatta migreringsarbetet. | - |
| Cloud 4 | 41 | Docker-konfiguration för klienten och API:t samt Docker Compose. PR #86, #87 och #92. | - |
| Fullstack 2 | 42 | GraphQL-schema, resolvers och användning av GraphQL i klienten. PR #105, #107, #108 och #127. | - |
| Cloud 1 | 44 | Byggande av container images i CI. PR #112. Ingen verifierad deployment till Azure Container Apps. | - |
| Cloud 2 | 45 | Jag har inte hittat något verifierat eget arbete med Azure Functions eller serverless. | - |
| Fullstack 8 | 46 | Jag har inte hittat tillräckligt med verifierade egna ändringar kopplade till OWASP. | - |
| Fullstack 9 | 47 | Jag har inte hittat någon verifierad egen implementation av headless CMS eller webhooks. | - |
| Fullstack 6 | 48 | Utpost använder Vue för att rendera vyerna i webbläsaren. Ingen verifierad egen SSR- eller Nuxt-implementation. | - |
| Fullstack 7 | 48 | Prestandaarbete med Lighthouse, performance budgets och förbättringar av layout shift på branchen `m10-matning`. | - |
| Cloud 9 | 49 | AI-verktyg och automatisering för DevOps i utvecklingsflödet. | - |
| Fullstack 15 | 49 | Att tolka, granska och anpassa AI-genererad kod. | - |
| Fullstack 19 | 50 | Dokumentation av tekniska alternativ och konsekvenser i samband med databasbeslutet. PR #91. | - |


**Siktar på VG:** Nej.

---

## Vecka 38 - Vue och komponenter
**Kursmål:** Fullstack 4

### Vad jag har lärt mig

Under arbetet med Vue blev det tydligare för mig hur en frontend kan delas upp i mindre komponenter. Det gör koden lättare att läsa och ändra.

När man flyttar något från React till Vue räcker det inte att bara kopiera komponenten. Man behöver också anpassa syntaxen och hur data och uppdateringar fungerar.

### Koppling till Utpost

I projektet har delar av den tidigare klienten flyttats till Vue. Det syns bland annat i PR #48, som handlar om Tours-vyn, och PR #88 med HomeView.

### Det vill jag bli bättre på

Jag vill bli säkrare på hur man delar upp större vyer i komponenter och hur komponenterna kan återanvändas.

**Siktar på VG:** Nej.

---

## Vecka 39 - Routing och CI
**Kursmål:** Fullstack 5, Cloud 3

### Vad jag har lärt mig

Vue Router används för att navigera mellan olika vyer utan att hela sidan behöver laddas om. Det är också viktigt att tänka på hur routes organiseras när projektet växer.

CI handlar om att automatiskt kontrollera kodändringar. Med GitHub Actions kan till exempel lint, tester och build köras när någon skickar in en ändring.

### Koppling till Utpost

Routingarbetet syns bland annat i PR #29, där Vue Router och porteringen av guider behandlades.

För CI finns workflow-filen `.github/workflows/ci.yml`. PR #36 handlade om att sätta upp CI för main.

### Det vill jag bli bättre på

Jag vill förstå Pinia bättre och lära mig mer om hur route guards kan användas för att skydda sidor som kräver inloggning.

**Siktar på VG:** Nej.

---

## Vecka 40 - TypeScript och tester
**Kursmål:** Fullstack 3, Cloud 5, Cloud 6

### Vad jag har lärt mig

TypeScript hjälper till att hitta fel redan när koden kontrolleras, i stället för att problemen upptäcks först när applikationen körs. Gemensamma typer är också användbara när flera delar av projektet arbetar med samma data.

Jag har också fått en bättre bild av skillnaden mellan olika kvalitetskontroller. ESLint kontrollerar bland annat kodproblem, Prettier håller formateringen konsekvent och typecheck hittar typfel.

Komponenttester är ett sätt att kontrollera att en viss del av gränssnittet fungerar som tänkt.

### Koppling till Utpost

TypeScript-arbetet syns bland annat i PR #51, där `routes.js` flyttades till TypeScript, och PR #50 med gemensamma typer.

Typecheck dokumenterades i projektet i samband med PR #76. För Vue finns också komponenttester, bland annat i PR #55 för GuideView.

### Det vill jag bli bättre på

Jag vill bli bättre på att välja vad som behöver testas och skriva tester som också fångar fel som kan uppstå när befintlig kod ändras.

**Siktar på VG:** Nej.

---

## Vecka 41 - Databaser och Docker
**Kursmål:** Fullstack 1, Cloud 4

### Vad jag har lärt mig

En viktig skillnad mellan PostgreSQL och MongoDB är hur data lagras. PostgreSQL använder tabeller och relationer, medan MongoDB lagrar information i dokument.

Jag har också arbetat med Docker och förstått bättre hur Dockerfile och Docker Compose används. En Dockerfile beskriver hur en image byggs, medan Compose gör det möjligt att starta flera tjänster tillsammans.

### Koppling till Utpost

Ett av projektets större arbeten var migreringen av tour-loggar från PostgreSQL till MongoDB. Det syns i PR #128 och det fortsatta arbetet med migreringen.

Docker-konfigurationen finns i `client/Dockerfile` och `api/Dockerfile`. Tjänsterna sätts också upp tillsammans med Docker Compose. Relaterade ändringar finns i PR #86, #87 och #92.

### Det vill jag bli bättre på

Jag vill förstå MongoDB:s dokumentstruktur bättre och få mer erfarenhet av Docker-nätverk och volymer.

**Siktar på VG:** Nej.

---

## Vecka 42 - GraphQL
**Kursmål:** Fullstack 2

### Vad jag har lärt mig

GraphQL är ett alternativ till vanliga REST-anrop. Klienten kan själv ange vilken data den behöver genom en query.

Schemat beskriver vilka typer och operationer API:et erbjuder. Queries används för att läsa data och mutations för att ändra den. Resolvers kopplar sedan operationerna till den kod som hämtar eller uppdaterar informationen.

### Koppling till Utpost

GraphQL har införts i både API:t och klienten. Arbetet med schema och resolvers syns i PR #105 och #107. Klientens användning av GraphQL finns i PR #108. PR #127 handlar bland annat om urql och GraphQL Code Generation.

### Det vill jag bli bättre på

Jag vill förstå DataLoader bättre och hur det kan användas för att undvika N+1-problemet när API:et hämtar relaterad data.

**Siktar på VG:** Nej.

---

## Vecka 44 - Hosting och molntjänster
**Kursmål:** Cloud 1

### Vad jag har lärt mig

När en applikation ska driftsättas behöver den kunna köras utanför utvecklingsdatorn. Containrar gör det enklare att paketera applikationen och köra den i olika miljöer.

CI kan också användas för att automatisera bygget av container images, så att samma typ av artefakt kan användas vidare i driftsättningen.

### Koppling till Utpost

I Utpost finns arbete med att bygga container images i CI. Det syns bland annat i PR #112 och M4-arbetet.

Docker-konfigurationen för klienten och API:t är också en del av projektets containerbaserade lösning.

Jag har däremot inget verifierat eget exempel på att jag har driftsatt applikationen till Azure Container Apps.

### Det vill jag bli bättre på

Jag vill själv kunna gå igenom hela processen från en merge i GitHub till en fungerande deployment i Azure Container Apps.

**Siktar på VG:** Nej.

---

## Vecka 45 - Serverless
**Kursmål:** Cloud 2

### Vad jag har lärt mig

Serverless innebär att molnplattformen hanterar mycket av infrastrukturen. Azure Functions kan till exempel köra kod när en viss händelse inträffar.

En sak som är viktig att känna till är cold start. Det kan ta längre tid att svara när en funktion behöver startas upp innan den kan köras.

### Koppling till Utpost

Jag har inte hittat något verifierat eget arbete med Azure Functions eller serverless i projektet. Därför har jag inget konkret exempel att hänvisa till från Utpost för det här kursmålet.

### Det vill jag bli bättre på

Jag vill testa att skapa en Azure Function och förstå hur triggers och deployment fungerar i praktiken.

**Siktar på VG:** Nej.

---

## Vecka 46 - OWASP och säkerhet
**Kursmål:** Fullstack 8

### Vad jag har lärt mig

Säkerhet behöver finnas med både i frontend och backend. Det räcker inte att gömma en knapp i gränssnittet om API:et ändå tillåter en användare att utföra en otillåten handling.

Jag har också förstått vikten av att kontrollera inkommande data och att skilja mellan autentisering och auktorisering. Det handlar både om vem användaren är och vad användaren får göra.

### Koppling till Utpost

Jag har ännu inte hittat tillräckligt med verifierade egna kodändringar som tydligt visar mitt arbete med OWASP under den här delen av kursen.

### Det vill jag bli bättre på

Jag vill bli bättre på att identifiera vanliga säkerhetsproblem i API:er och förstå hur man förebygger dem genom validering och behörighetskontroller.

**Siktar på VG:** Nej.

---

## Vecka 47 - Headless CMS
**Kursmål:** Fullstack 9

### Vad jag har lärt mig

Ett headless CMS skiljer innehållshanteringen från själva frontendapplikationen. Innehållet hämtas via ett API och kan användas av olika klienter.

Webhooks kan användas för att meddela andra delar av systemet när innehåll ändras. På så sätt behöver systemen inte hela tiden kontrollera om något har uppdaterats.

### Koppling till Utpost

Jag har inte hittat någon verifierad egen implementation av ett headless CMS eller webhooks i Utpost. Därför kan jag inte koppla kursmålet till en specifik ändring i min kod.

### Det vill jag bli bättre på

Jag vill prova att koppla ett CMS till en frontend och se hur innehåll kan hämtas och uppdateras via ett API.

**Siktar på VG:** Nej.

---

## Vecka 48 - Rendering och prestanda
**Kursmål:** Fullstack 6, Fullstack 7

### Vad jag har lärt mig

Det finns olika sätt att rendera en webbapplikation. I CSR sker renderingen i webbläsaren, medan SSR innebär att HTML skapas på servern. SSG innebär att sidorna skapas redan under byggprocessen.

Jag har också lärt mig mer om hur prestanda kan mätas. Lighthouse ger en bild av hur en sida fungerar och performance budgets gör det möjligt att sätta gränser som projektet ska försöka hålla.

### Koppling till Utpost

Utpost-klienten är byggd med Vue och renderar vyerna i webbläsaren. Jag har däremot inget verifierat eget arbete med SSR eller Nuxt.

Prestandaarbetet syns på branchen `m10-matning`. Där finns bland annat commits om Lighthouse performance budgets, mätning av routes och förbättringar av layout shift.

### Det vill jag bli bättre på

Jag vill bli bättre på att tolka Lighthouse-resultat och avgöra vilka förbättringar som faktiskt gör störst skillnad för användaren.

**Siktar på VG:** Nej.

---

## Vecka 49 - Tekniska beslut
**Kursmål:** Fullstack 19

### Vad jag har lärt mig

När man väljer teknik behöver man tänka på mer än vad som verkar enklast just nu. Ett beslut kan påverka hur mycket arbete som krävs senare och hur enkelt systemet blir att underhålla.

Det är därför viktigt att jämföra alternativ och dokumentera varför ett visst val passar projektet bättre än de andra.

### Koppling till Utpost

I Utpost finns ett dokumenterat beslut om databasen i `docs/decisions/databas.md`. PR #91 innehåller arbetet med att beskriva databasalternativ, konsekvenser och en plan för migreringen.

Det är ett konkret exempel på hur ett tekniskt val kan motiveras utifrån projektets behov.

### Det vill jag bli bättre på

Jag vill bli bättre på att förklara varför jag väljer en viss lösning och även beskriva vad man förlorar genom att välja bort alternativen.

**Siktar på VG:** Nej.
