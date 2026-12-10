
## Prøveeksamen – uke 50: Web, database, integrasjon og selvstendig drift

## Grunnlag fra uke 49

Dette prosjektet bygger videre på servermiljøet som jeg etablerte i uke 49.

Jeg har beholdt eksisterende Active Directory, DNS, nettverksoppsett, brukere, sikkerhetsgrupper, filtilgang og Group Policy.

I uke 50 har jeg utvidet miljøet med IIS, SQL Server, database, autentisering og integrasjon mellom tjenestene.

## Sjekkpunkt A – Kort helsesjekk av uke 49-miljøet

Formålet med helsesjekken var å kontrollere at det eksisterende servermiljøet fra uke 49 fortsatt fungerer før jeg begynner med webserver, database og integrasjon.

Jeg brukte det eksisterende miljøet uten å installere tjenester på nytt eller opprette nye brukere.

## Kontroll av IP-adresser på SERVER01

Jeg brukte hostname for å bekrefte servernavnet og ipconfig for å kontrollere nettverksinnstillingene.

Nettverksinnstilling

IP-adresse

Servernavn

SERVER01

Ekstern IP-adresse

192.168.1.104

Intern IP-adresse

172.22.50.1

Subnettmaske

255.255.255.0

Standard gateway

192.168.1.1

Resultat: IP-adressene stemmer med nettverksoppsettet fra uke 49.

## Kontroll av DNS

På CLIENT01 brukte jeg følgende kommandoer:

nslookup server01.fjordtek.test

nslookup fjordtek.test

Begge oppslagene returnerte de forventede IP-adressene. CLIENT01 bruker SERVER01 som DNS-server.

Resultat: DNS fungerer uten timeout, og klienten finner både serveren og domenet.

## Kontroll av innlogging med domenebruker

Jeg logget inn på CLIENT01 med domenebrukeren FJORDTEK\adm02.

Deretter brukte jeg kommandoen whoami for å kontrollere hvilken bruker som var logget inn.

Kommandoen returnerte fjordtek\adm02.

Resultat: Innlogging med domenebruker fungerer som forventet.

## Kontroll av gruppebasert filtilgang

Jeg testet tilgang til den delte mappen:

\\SERVER01.fjordtek.test\Felles

Jeg brukte to forskjellige domenebrukere for å kontrollere tilgangsstyringen.

Bruker

Forventet resultat

Faktisk resultat

adm02

Tilgang tillatt

Tilgang tillatt

support03

Tilgang nektet

Tilgang nektet

Brukeren adm02 fikk tilgang til mappen, mens support03 fikk en melding om manglende tillatelse.

Resultat: Gruppebasert tilgangsstyring fungerer som forventet. Brukere uten nødvendige rettigheter får ikke tilgang til den delte mappen.

## Kontroll av Group Policy

På CLIENT01 åpnet jeg CMD som administrator og brukte kommandoen:

gpresult /r /scope computer

Under Applied Group Policy Objects fant jeg:

GPO-CLIENT01-Sikkerhet

Default Domain Policy

## Resultat: GPO-en fra uke 49 er fortsatt anvendt på CLIENT01.

## Avvik og reparasjoner

Ingen avvik ble funnet under helsesjekken. Det var derfor ikke nødvendig å endre nettverksinnstillinger, brukere, grupper eller Group Policy.

Ingen reparasjoner var nødvendige.

## Konklusjon

Alle fem kontrollpunktene ble gjennomført med forventet resultat.

Helsesjekken viser at grunnmiljøet fra uke 49 fortsatt fungerer. DNS, domenepålogging, gruppebasert filtilgang og sentral administrasjon fungerer som forventet.

Jeg har derfor et fungerende grunnmiljø som jeg kan bygge videre på med webserver, database og integrasjon.

Status: Sjekkpunkt A – Fullført.

## Sjekkpunkt B – ER-diagram

### ER-diagram – FjordTek supportsystem

### Kravspesifikasjon – FjordTek supportsystem

- Systemet skal kunne lagre kunder, ansatte, supportsaker og kategorier.
- En kunde skal kunne ha flere supportsaker.
- Hver supportsak skal være knyttet til én kunde.
- En supportsak skal kunne knyttes til en ansatt og en kategori.
- Systemet skal kunne vise åpne og lukkede supportsaker.
- Det skal være mulig å hente, filtrere og oppdatere data med SQL.
- Tilgang til systemet skal begrenses til autoriserte brukere.
- Personopplysninger skal beskyttes, og unødvendige opplysninger skal ikke lagres.

ER-diagrammet og databasestrukturen er bygget med utgangspunkt i disse kravene.

<img width="2556" height="1331" alt="image" src="https://github.com/user-attachments/assets/c397bd2e-f9f6-4c87-8fb5-1b574898b516" />

Beskrivelse av ER-diagrammet

Jeg har laget et ER-diagram i dbdiagram.io for FjordTek sitt supportsystem. Modellen består av fire tabeller: Kunde, Supportsak, Ansatt og Kategori.

Jeg har brukt primærnøkler, fremmednøkler og passende datatyper for å organisere informasjonen og koble tabellene sammen.

Viktigste relasjon

Den viktigste relasjonen er mellom Kunde og Supportsak. En kunde kan ha flere supportsaker, men hver supportsak tilhører én kunde.

Denne relasjonen er viktig fordi systemet skal kunne vise alle åpne supportsaker for en bestemt kunde.

Personopplysninger

Følgende felt inneholder personopplysninger:

Kundens navn, e-post og telefonnummer.

Ansattes navn, e-post og avdeling.

Beskrivelsen av en supportsak kan også inneholde personopplysninger.

Disse opplysningene må beskyttes mot uautorisert tilgang.

Opplysninger jeg ikke ville lagret

Jeg ville ikke lagret personnummer fordi det ikke er nødvendig for supportsystemet. Systemet skal bare lagre opplysninger som er nødvendige for formålet.

Utvidet nivå – Kategori

Jeg valgte å utvide modellen med tabellen Kategori.

Jeg la til kategori_id som fremmednøkkel i Supportsak. En supportsak kan ha én kategori, og en kategori kan brukes på mange supportsaker.

Dette gjør det enklere å organisere og filtrere supportsaker.

Konklusjon

ER-modellen viser hvordan kunder, supportsaker, ansatte og kategorier henger sammen. Modellen danner grunnlaget for videre utvikling av databasen.

## Sjekkpunkt C – IIS som ny tjeneste

<img width="2538" height="1352" alt="image" src="https://github.com/user-attachments/assets/a1b406b7-4f5a-4b35-b193-12064389bf35" />

<img width="2544" height="1383" alt="image" src="https://github.com/user-attachments/assets/a9721652-734e-454d-98db-74709dc2d407" />

<img width="1045" height="937" alt="image" src="https://github.com/user-attachments/assets/1c7d5a0f-4f9e-42e6-8581-563eb1230ab8" />

<img width="1049" height="892" alt="image" src="https://github.com/user-attachments/assets/4db00d0c-ba29-4f33-a91c-62534635a7ea" />

Installasjon og konfigurering av IIS

Jeg installerte Web Server (IIS) på SERVER01 gjennom Server Manager. Deretter opprettet jeg en enkel HTML-nettside for FjordTek Support i mappen C:\inetpub\wwwroot.

DNS-konfigurasjon

Jeg opprettet en DNS A-record med følgende informasjon:

Navn: support

Domene: fjordtek.test

FQDN: support.fjordtek.test

IP-adresse: 192.168.1.104

Testing og verifisering

Jeg testet nettsiden både lokalt på SERVER01 og fra CLIENT01. Jeg brukte også nslookup support.fjordtek.test for å kontrollere at DNS returnerte riktig IP-adresse.

Nettsiden fungerte både med IP-adresse og DNS-navn.

Dokumentasjon



Sikkerhet

Nettsiden bruker HTTP på port 80. HTTP krypterer ikke kommunikasjonen. I et produksjonsmiljø bør HTTPS brukes for å beskytte informasjonen.

Konklusjon

IIS og DNS fungerer som forventet. CLIENT01 kan åpne FjordTek Support ved hjelp av DNS-navnet support.fjordtek.test.

## Sjekkpunkt D – bygg databasen fra ditt eget ER-diagram

## Steg 1 – få lokal databaseforbindelse

<img width="2555" height="1346" alt="image" src="https://github.com/user-attachments/assets/aafd60d3-42cd-4808-9121-cf20853af210" />

<img width="2545" height="1367" alt="image" src="https://github.com/user-attachments/assets/5318d799-acfa-416c-ac48-116e2de49a85" />

Steg 1 – Få lokal databaseforbindelse

Jeg installerte SQL Server 2025 Express og SQL Server Management Studio (SSMS) på SERVER01.

Jeg kontrollerte at tjenesten SQL Server (SQLEXPRESS) hadde status Running.

Jeg koblet til lokalt med localhost\SQLEXPRESS og Windows Authentication med administratorkontoen.

Ved første tilkobling fikk jeg en sertifikatfeil. Etter feilsøking fungerte tilkoblingen.

Jeg testet lokal tilkobling først for å sikre at SQL Server fungerte før jeg begynte med nettverkstilgang.

Resultat: Lokal tilkobling fungerer.

## Steg 2 – opprett databasen

<img width="2547" height="1369" alt="image" src="https://github.com/user-attachments/assets/de272e58-f98d-4736-ae33-0121334a7dd6" />

Jeg opprettet databasen FjordTek i SQL Server Management Studio (SSMS). Jeg brukte mitt eget ER-diagram fra sjekkpunkt B som fasit.

Tabellstruktur

Databasen inneholder fire tabeller:

| Tabell | Primærnøkkel | Fremmednøkkel |
|---|---|---|
| Kunde | kunde_id | Ingen |
| Ansatt | ansatt_id | Ingen |
| Kategori | kategori_id | Ingen |
| Supportsak | sak_id | kunde_id, ansatt_id, kategori_id |

Datatyper

Jeg brukte følgende datatyper:

- INT for ID-er og nøkler.
- VARCHAR for navn, e-post, telefon, tittel og status.
- TEXT for beskrivelse.
- DATETIME for opprettelsesdato.

 Relasjoner

Jeg kontrollerte at fremmednøklene i Supportsak peker til riktige primærnøkler i Kunde, Ansatt og Kategori.

En kunde kan ha flere supportsaker. En ansatt kan behandle flere supportsaker, og en kategori kan inneholde flere supportsaker.

Hver supportsak må ha en kunde, mens ansatt og kategori kan være tomme.

Testdata

Jeg la inn 3 kunder, 2 ansatte, 3 kategorier og 3 supportsaker.

Jeg brukte SELECT og JOIN for å kontrollere testdataene og sammenhengen mellom tabellene.

 Sammenligning med ER-diagram

Jeg sammenlignet tabellene, primærnøklene, fremmednøklene, datatypene og relasjonene med ER-diagrammet.

Jeg fant ingen avvik mellom modellen og databasestrukturen. Det var derfor ikke nødvendig å endre databasen eller ER-diagrammet.

Konklusjon

Databasen fungerer som forventet og samsvarer med ER-diagrammet.

## Steg 3 – legg inn testdata

<img width="2539" height="1354" alt="image" src="https://github.com/user-attachments/assets/fb0c6b97-dfaa-45a9-811f-34460f79ad22" />

Jeg brukte INSERT INTO for å legge inn testdata i FjordTek-databasen.

 Oversikt over testdata

| Tabell | Antall rader |
|---|---:|
| Kunde | 3 |
| Ansatt | 2 |
| Kategori | 3 |
| Supportsak | 4 |
| Totalt | 12 |

Jeg brukte fiktive kunde- og ansattopplysninger for å beskytte personvernet.

Kontroll av én-til-mange-relasjon

Jeg la inn en ekstra supportsak med tittelen Skriverproblem for Testkunde 1.

Jeg brukte LEFT JOIN, COUNT og GROUP BY for å kontrollere hvor mange supportsaker hver kunde har.

Resultatet viste:

- Testkunde 1 har 2 supportsaker.
- Testkunde 2 har 1 supportsak.
- Testkunde 3 har 1 supportsak.

Dette bekrefter at én-til-mange-relasjonen mellom Kunde og Supportsak fungerer.

Kontroll av fremmednøkler

Jeg brukte LEFT JOIN for å kontrollere sammenhengen mellom Supportsak, Kunde, Ansatt og Kategori.

Resultatet viste at alle fire supportsakene peker til eksisterende kunder, ansatte og kategorier.

 Konklusjon

Databasen inneholder nok testdata til å teste relasjonene og SQL-spørringene. Alle kontrollene ga forventet resultat.

## Steg 4 – vis at dataene kan brukes

<img width="2557" height="1359" alt="image" src="https://github.com/user-attachments/assets/4e720e9b-3d57-4586-9a59-106f397db705" />

Jeg gjennomførte fire forskjellige SQL-spørringer for å kontrollere at dataene i FjordTek-databasen kan brukes.

SELECT

Jeg brukte SELECT * FROM Kunde for å vise alle kundene i databasen.

Resultatet viste tre kunder med kunde-ID, navn, e-post og telefonnummer.

 SELECT med WHERE

Jeg brukte WHERE status = 'Open' for å vise bare åpne supportsaker.

Resultatet viste to åpne supportsaker før oppdateringen.

WHERE brukes til å filtrere data uten å endre innholdet i databasen.

INNER JOIN

Jeg brukte INNER JOIN for å koble sammen Kunde og Supportsak.

Tabeller: Kunde og Supportsak.

Primærnøkkel (PK): Kunde.kunde_id.

Fremmednøkkel (FK): Supportsak.kunde_id.

Disse feltene kan kobles sammen fordi fremmednøkkelen i Supportsak peker til primærnøkkelen i Kunde.

Dette samsvarer med én-til-mange-relasjonen i ER-diagrammet. Én kunde kan ha flere supportsaker.

Resultatet viste fire supportsaker med riktig kundenavn og status.

4. Kontrollert UPDATE

Jeg valgte supportsaken Skriverproblem med sak_id = 4.

Jeg fulgte en trygg arbeidsmetode:

Brukte SELECT for å kontrollere raden.

Kontrollerte at status var Open.

Brukte UPDATE med WHERE sak_id = 4.

Kontrollerte at SQL Server viste «1 row affected».

Brukte SELECT igjen for å bekrefte endringen.

Supportsak

Før UPDATE

Etter UPDATE

Skriverproblem

Open

Lukket

Hvorfor er UPDATE uten WHERE farlig?

En UPDATE uten WHERE kan endre alle radene i tabellen. Dette kan føre til feil i databasen og tap av korrekt informasjon.

Ved å bruke primærnøkkelen sak_id i WHERE sikret jeg at bare én bestemt supportsak ble endret.

Konklusjon

Alle fire SQL-spørringene fungerte som forventet. Jeg har vist at dataene kan hentes, filtreres, kobles sammen og oppdateres på en kontrollert måte.

## Steg 5 – kontroller databasen

<img width="2559" height="1393" alt="image" src="https://github.com/user-attachments/assets/5afeea28-2b71-495c-9a27-ad33b2229627" />

Jeg gjennomførte en avsluttende kontroll av FjordTek-databasen for å sikre at grunnoppgaven fungerer som forventet.

Kontrollresultater

| Kontroll | Resultat |
|---|---|
| SQL Server kjører | OK |
| Databasen kan åpnes | OK |
| Tabellene følger ER-diagrammet | OK |
| PK og FK fungerer | OK |
| Testdata finnes | OK |
| SELECT fungerer | OK |
| WHERE fungerer | OK |
| JOIN fungerer | OK |
| UPDATE endrer riktig rad | OK |

Databasen inneholder totalt 12 rader med testdata fordelt på fire tabeller.

Jeg kontrollerte også at supportsaken Skriverproblem fortsatt hadde status Lukket etter oppdateringen.

Sammenheng mellom krav og ferdig database

Kravspesifikasjon → ER-diagram → Tabeller → PK/FK → Data → SQL

- **Kravspesifikasjon:** Beskriver hva supportsystemet skal inneholde.
- **ER-diagram:** Viser hvordan databasen skal bygges opp.
- **Tabeller:** Lagrer informasjon om kunder, ansatte, kategorier og supportsaker.
- **PK/FK:** Identifiserer rader og oppretter relasjoner mellom tabellene.
- **Data:** Gjør det mulig å teste supportsystemet.
- **SQL:** Brukes til å hente, filtrere, koble sammen og oppdatere data.

Avvik og reparasjoner

Jeg fant ingen avvik under den avsluttende kontrollen. Det var ikke nødvendig å gjøre flere endringer.

Konklusjon

Jeg har installert SQL Server, opprettet en database basert på mitt eget ER-diagram, lagt inn testdata og gjennomført nødvendige SQL-spørringer.

Databasen fungerer lokalt på SERVER01 og oppfyller kravene i grunnoppgaven.

## Gi AD-gruppen tilgang til SQL Server

<img width="2554" height="1336" alt="image" src="https://github.com/user-attachments/assets/7d1208b9-06dd-4587-bc25-19a159b90778" />

<img width="2559" height="1363" alt="image" src="https://github.com/user-attachments/assets/f970853d-73d1-4b9b-9f85-1388c0b56743" />

<img width="2541" height="1411" alt="image" src="https://github.com/user-attachments/assets/c24cc7e6-7ca0-49d2-ba6b-aafccf190246" />

<img width="1059" height="884" alt="image" src="https://github.com/user-attachments/assets/d6e4ff21-94b9-4821-a38f-3e3f3c6818fa" />

<img width="1123" height="916" alt="image" src="https://github.com/user-attachments/assets/d4d13205-2fbd-4d5a-98d9-26f736ec756e" />

Jeg opprettet sikkerhetsgruppen GG-FjordTek-Database i Active Directory og la til brukeren support01.

Jeg kontrollerte gruppemedlemskapet på CLIENT01 med kommandoen whoami /groups. Resultatet viste at brukeren var medlem av databasegruppen.

Feilsøking og nettverk

Da jeg forsøkte å koble CLIENT01 til SQL Server, fikk jeg først en tilkoblingsfeil.

Jeg gjennomførte følgende feilsøking:

Kontrollerte nettverksforbindelsen med ping.

Aktiverte TCP/IP i SQL Server Configuration Manager.

Startet SQL Server-tjenesten på nytt.

Kontrollerte TCP-port 61642.

Konfigurerte en brannmurregel for SQL Server.

Testet forbindelsen med Test-NetConnection.

Resultatet viste TcpTestSucceeded: True.

Testing fra CLIENT01

Siden CLIENT01 ikke hadde SSMS eller internettilgang, brukte jeg Windows PowerShell til å koble til databasen med Windows-autentisering.

Jeg testet tilkoblingen med brukeren FJORDTEK\support01.

Resultater:

SQL-tilkobling: Open.

Nettverksforbindelse: Vellykket.

SQL-spørring: Vellykket.

Resultat fra SQL-spørringen: 3.

Sikkerhet

Jeg brukte en sikkerhetsgruppe i Active Directory for å administrere databasetilgangen. Dette gjør tilgangsstyringen enklere og mer oversiktlig.

Konklusjon

Jeg har installert, konfigurert og testet SQL Server. Databasen fungerer lokalt på SERVER01 og kan nås fra CLIENT01.

Jeg fant en tilkoblingsfeil, gjennomførte systematisk feilsøking og løste problemet.


## Test tilgangsmodellen

<img width="1119" height="905" alt="image" src="https://github.com/user-attachments/assets/2db472dc-e2ba-429c-8cea-c818d0dde122" />

### Test av tilgangsmodellen

**Test 1 – Bruker i gruppen**

Jeg logget inn på CLIENT01 med brukeren `support01`, som er medlem av `GG-FjordTek-Database`.

Tilkoblingen til databasen fungerte, og SQL-spørringen returnerte resultatet 3.

Resultat: Bestått.

**Test 2 – Bruker utenfor gruppen**

Jeg logget inn på CLIENT01 med brukeren `adm02`, som ikke er medlem av databasegruppen.

Da jeg forsøkte å koble til databasen, ble tilgangen avvist med feilmeldingen «Login failed».

Resultat: Bestått.

### Forklaring av tilgangsmodellen

Bruker → GG-FjordTek-Database → Windows Authentication → SQL Server login → Database user → Database-rettigheter.

Windows Authentication identifiserer domenebrukeren. SQL Server bruker gruppens login og tilhørende databasebruker til å gi tildelte rettigheter.

Testene viser at brukeren i gruppen fikk tilgang, mens brukeren utenfor gruppen ble avvist.

**Konklusjon:** Tilgangsmodellen fungerer som forventet.

## Utvidet nivå – SQL lokalt

### Utvidelse av ER-modellen

Jeg utvidet ER-modellen med tabellen Kategori. Dette gjør det enklere å organisere supportsaker etter ulike kategorier, for eksempel nettverk, maskinvare og programvare.

 Forskjellen mellom databaseroller

- **db_datareader:** Gir tilgang til å lese data.
- **db_datawriter:** Gir tilgang til å legge til, endre og slette data.
- **db_owner:** Gir full kontroll over databasen.

Brukere bør bare få de rettighetene de trenger for å utføre arbeidsoppgavene sine. Dette kalles prinsippet om minste privilegium.

Dataminimering

Databasen inneholder bare opplysninger som er relevante for supportsystemet. Jeg har ikke inkludert fødselsnummer, passord eller andre unødvendige personopplysninger.

Jeg brukte fiktive testdata i stedet for ekte kundeopplysninger.

Databaseadministrator og vanlig databasebruker

En databaseadministrator har ansvar for administrasjon, sikkerhet, vedlikehold og tilgangsstyring.

En vanlig databasebruker skal bare ha tilgang til funksjonene og opplysningene som er nødvendige for arbeidet.

Integrasjon med Active Directory

Jeg opprettet sikkerhetsgruppen GG-FjordTek-Database og testet tilgangsmodellen fra CLIENT01.

Brukeren support01 fikk tilgang til databasen, mens brukeren adm02, som ikke var medlem av gruppen, ble avvist.

Dette viser hvordan Active Directory og SQL Server kan samarbeide om sikker tilgangsstyring.



## Sjekkpunkt E – SQL Server som nettverkstjeneste

Målet var å gjøre SQL Server tilgjengelig fra CLIENT01 over nettverket.

### TCP/IP-konfigurasjon

Jeg åpnet SQL Server Configuration Manager og aktiverte TCP/IP under Protocols for SQLEXPRESS. Deretter startet jeg SQL Server-tjenesten på nytt.

### TCP-port

Jeg undersøkte TCP/IP Properties under IP Addresses og IPAll.

SQL Server brukte den dynamiske TCP-porten 61642.

Jeg kontrollerte at serveren lyttet på porten med PowerShell:

`Get-NetTCPConnection -LocalPort 61642 -State Listen`

Resultatet viste Listen.

### Windows Firewall

Jeg konfigurerte en innkommende brannmurregel for TCP-port 61642 slik at CLIENT01 kunne kommunisere med SQL Server.

### Navneoppslag og nettverk

Jeg testet forbindelsen fra CLIENT01 med:

`ping SERVER01`

SERVER01 ble identifisert som server01.fjordtek.test med IP-adressen 192.168.1.104. Ping-testen viste 0 % pakketap.

### Porttest fra CLIENT01

Jeg brukte følgende kommando:

`Test-NetConnection 192.168.1.104 -Port 61642`

Resultat: TcpTestSucceeded: True.

Dette bekreftet at CLIENT01 kunne nå SQL Server-porten over nettverket.

### Tilkobling fra klientverktøy

CLIENT01 hadde ikke SSMS eller internettilgang. Derfor brukte jeg Windows PowerShell som klientverktøy.

Jeg koblet til databasen med Windows Authentication og brukeren support01.

Resultatet viste Open, og en SQL-spørring returnerte resultatet 3.

### Avvik og reparasjoner

Den første tilkoblingen mislyktes. Jeg gjennomførte systematisk feilsøking ved å kontrollere nettverk, TCP/IP, SQL Server-tjenesten, TCP-port og Windows Firewall.

Etter konfigurasjonen fungerte tilkoblingen ved bruk av serverens IP-adresse og TCP-port.

### Sammenheng mellom tjenestene

CLIENT01 → DNS → IP → TCP-port → Windows Firewall → SQL Server → Database.

DNS oversetter servernavnet til en IP-adresse. TCP-porten identifiserer SQL Server-tjenesten. Brannmuren kontrollerer nettverkstilgangen, mens SQL Server kontrollerer brukerens identitet og databaserettigheter.

### Refleksjon

Port 61642 er en dynamisk port og kan endres. En fast TCP-port kan gjøre brannmurkonfigurasjon og videre drift mer forutsigbar.

### Konklusjon

SQL Server fungerer som en nettverkstjeneste. CLIENT01 kan koble til databasen på SERVER01 og gjennomføre SQL-spørringer.

## Stoppregel – sjekkpunkt E

<img width="2521" height="1354" alt="image" src="https://github.com/user-attachments/assets/612ee890-3e62-4ba6-a2cd-a21597a17944" />

### Kontroll av kryptert SQL-tilkobling

Jeg brukte `sys.dm_exec_connections` i SSMS for å kontrollere kryptering, autentisering og nettverkstilkobling.

**Resultat fra CLIENT01:**

- Client IP: 192.168.1.109
- Net transport: TCP
- Auth scheme: NTLM
- Encrypt option: FALSE

Resultatet viser at CLIENT01 kommuniserer med SQL Server over TCP og bruker Windows Authentication. Forbindelsen er ikke kryptert.

I et produksjonsmiljø bør SQL-forbindelsen sikres med TLS og et gyldig sertifikat.


## Sjekkpunkt F – velg ett integrasjonsspor

## Spor 1 – identitet og web

<img width="1057" height="902" alt="image" src="https://github.com/user-attachments/assets/2860be72-b740-4092-b152-9e413ed233e4" />

<img width="1051" height="952" alt="image" src="https://github.com/user-attachments/assets/4c9130c1-cd2a-49b5-b407-c35f4085c30a" />

Jeg valgte spor 1 for å integrere Active Directory med IIS. Målet var å sikre den interne nettsiden slik at bare brukere med riktig gruppemedlemskap får tilgang.

### Konfigurasjon av IIS

Jeg konfigurerte følgende på SERVER01:

- Windows Authentication ble aktivert.
- Anonymous Authentication ble deaktivert.
- URL Authorization ble brukt til tilgangsstyring.
- Standardregelen «Allow All Users» ble fjernet.
- En ny Allow-regel ble opprettet for FJORDTEK\GG-Support.

Tilgangen til nettsiden styres dermed gjennom gruppemedlemskap i Active Directory.

### Test 1 – Bruker med tilgang

Jeg logget inn på CLIENT01 med brukeren support01.

Jeg brukte kommandoen `whoami /groups` for å kontrollere gruppemedlemskapet. Brukeren var medlem av GG-Support.

Deretter åpnet jeg http://support.fjordtek.test og logget inn med domenebrukeren.

**Resultat:** Nettsiden åpnet seg som forventet. Brukeren fikk tilgang.

### Test 2 – Bruker uten tilgang

Jeg logget inn på CLIENT01 med brukeren adm02, som ikke er medlem av GG-Support.

Jeg forsøkte å åpne den samme nettsiden med denne domenebrukeren.

**Resultat:** Brukeren fikk ikke tilgang, og innloggingsvinduet kom tilbake.

### Testresultater

| Bruker | Medlem av GG-Support | Resultat |
|---|---|---|
| support01 | Ja | Tilgang godkjent |
| adm02 | Nei | Tilgang avvist |

### Autentisering og autorisasjon

**Autentisering:** Kontrollerer hvem brukeren er. Windows Authentication brukes til å bekrefte brukerens identitet gjennom domenet.

**Autorisasjon:** Bestemmer hvilke ressurser brukeren har tilgang til. IIS kontrollerer om brukeren er medlem av GG-Support.

En bruker kan ha gyldig brukernavn og passord uten å ha tilgang til nettsiden.

### Tilgangsmodell

Bruker → Active Directory → Windows Authentication → IIS Authorization Rules → Tilgang eller avvisning.

### Sikkerhet

Jeg brukte gruppebasert tilgangsstyring i stedet for å gi rettigheter til hver enkelt bruker. Dette gjør administrasjonen enklere og reduserer risikoen for uautorisert tilgang.

Løsningen følger prinsippet om minste privilegium.

Nettsiden bruker HTTP i testmiljøet. I et produksjonsmiljø bør HTTPS brukes for å beskytte kommunikasjonen.

### Konklusjon

Jeg har integrert Active Directory med IIS og begrenset tilgangen til den interne nettsiden.

Begge brukertestene ga forventet resultat. En bruker med riktig gruppemedlemskap fikk tilgang, mens en bruker utenfor gruppen ble avvist.

## Spor 2 – web og database

<img width="2549" height="1440" alt="image" src="https://github.com/user-attachments/assets/ddc0fced-ab18-426f-8f43-84d78674722d" />

<img width="1909" height="1012" alt="image" src="https://github.com/user-attachments/assets/c24c5d37-48b7-404b-ab2a-0f55fa0fe42c" />

<img width="2560" height="1377" alt="image" src="https://github.com/user-attachments/assets/e0e70027-65b9-418e-bdcd-d0cf131a6b9e" />

<img width="1006" height="835" alt="image" src="https://github.com/user-attachments/assets/42f30241-42c7-448a-8318-0c691ac1678c" />

<img width="2549" height="1428" alt="image" src="https://github.com/user-attachments/assets/103594d8-e8fc-42d6-957f-ab1ab78d33b6" />

## Spor 2 – Web og database

### Oppsett av backend

Jeg installerte ASP.NET 4.8 på SERVER01 og opprettet en enkel backend med filen `supportsaker.aspx` i IIS.

Backend kobler seg til FjordTek-databasen i SQL Server og kjører følgende SQL-spørring:

`SELECT COUNT(*) FROM dbo.Supportsak;`

### Sikkerhet og tilgangsstyring

- Jeg brukte Windows Authentication.
- Backend bruker IIS ApplicationPoolIdentity.
- Jeg ga applikasjonen SELECT-rettighet på tabellen Supportsak.
- Databasepassord og administratorkonto brukes ikke i frontend-koden.
- Løsningen følger prinsippet om minste privilegium.

### Testing

Jeg testet backend fra CLIENT01 med adressen:

`http://support.fjordtek.test/supportsaker.aspx`

Nettsiden viste 4 supportsaker. Jeg kontrollerte resultatet direkte i SQL Server Management Studio, som også viste 4 supportsaker.

### Resultat

Backend kommuniserer med databasen og viser riktig resultat på nettsiden.

### Forbedringsmuligheter

I et produksjonsmiljø ville jeg brukt HTTPS for å kryptere kommunikasjonen mellom klienten og webserveren.

## Viderekommet – kombiner sporene

<img width="1022" height="864" alt="image" src="https://github.com/user-attachments/assets/b662a533-69df-43a7-8625-a53ab7e97f60" />

Jeg har kombinert Active Directory, IIS, backend og SQL Server i FjordTek-systemet.

### Autentisering

Autentisering skjer i IIS ved hjelp av Windows Authentication. Brukeren identifiseres med sin domenekonto fra Active Directory. Anonymous Authentication er deaktivert.

### Autorisasjon

Autorisasjon skjer gjennom Authorization Rules i IIS. Gruppen FJORDTEK\GG-Support har tilgang til nettsiden og backend.

### Databaseforbindelse

Backend er utviklet med ASP.NET og kobler seg til FjordTek-databasen i SQL Server.

Backend bruker IIS Application Pool Identity (DefaultAppPool), som har SELECT-rettighet på tabellen Supportsak. Det brukes ikke databasepassord eller administratorkonto i frontend-koden.

### Testing og resultat

- support01 fikk tilgang til backend og kunne se antall supportsaker.
- Ved testing med adm02 i InPrivate ble tilgangen avvist med HTTP 401.
- Backend viste 4 supportsaker.
- Resultatet i nettleseren samsvarte med resultatet i SQL Server.

### Sikkerhet

Løsningen bruker gruppebasert tilgangsstyring og prinsippet om minste privilegium. Backend har kun fått nødvendig lesetilgang til Supportsak.

Nettsiden bruker HTTP i testmiljøet. I et produksjonsmiljø bør HTTPS benyttes.

### Konklusjon

Jeg har koblet sammen Active Directory, IIS, backend og SQL Server. Testene viser at backend kan hente informasjon fra databasen, og at tilgang kan begrenses gjennom IIS.

## Sjekkpunkt G – ukjent feilcase

<img width="1035" height="915" alt="image" src="https://github.com/user-attachments/assets/89ddd125-faf4-40a4-82cd-c008756a9cca" />

Sjekkpunkt G – Feilsøking

Symptom

Jeg opprettet et kontrollert feilscenario i testmiljøet. CLIENT01 fikk ikke tilgang til support.fjordtek.test.

Nettleseren viste feilmeldingen ERR_CONNECTION_TIMED_OUT.

Hypoteser

Det kan være en feil i DNS som hindrer klienten i å finne webserveren.

Det kan være en feil i IIS som gjør at nettsiden ikke er tilgjengelig.

Jeg tester begge hypotesene før jeg gjør endringer for å rette feilen.

<img width="1060" height="897" alt="image" src="https://github.com/user-attachments/assets/053f9d96-549c-4e24-a415-2c31586835d9" />

<img width="1110" height="615" alt="image" src="https://github.com/user-attachments/assets/eeec1d1b-15c3-4a46-904a-f7cd33be12c1" />

<img width="1036" height="853" alt="image" src="https://github.com/user-attachments/assets/ec89e6dc-a498-4cbc-a0af-9c7bbc576d64" />

<img width="1044" height="882" alt="image" src="https://github.com/user-attachments/assets/a3b28ce2-1b9e-488a-b3c3-62ba3f822062" />

### Tester

Jeg gjennomførte følgende tester for å avgrense problemet:

| Kommando | Resultat |
|---|---|
| nslookup support.fjordtek.test | Returnerte riktig IP-adresse: 192.168.1.104 |
| Test-NetConnection support.fjordtek.test -Port 80 | TcpTestSucceeded: False |
| Get-Service W3SVC | Running |
| Get-Website | Default Web Site: Stopped |

### Funn

DNS fungerte som forventet, og SERVER01 svarte på ping. Klienten kunne imidlertid ikke opprette en TCP-forbindelse på port 80.

IIS-tjenesten W3SVC kjørte, men Default Web Site var stoppet.

Hypotese 1 ble ikke støttet av testresultatet, mens hypotese 2 ble bekreftet.

### Løsning

Jeg startet nettstedet på SERVER01 med følgende PowerShell-kommando:

`Start-Website -Name "Default Web Site"`

Deretter brukte jeg `Get-Website` for å kontrollere at statusen var endret fra Stopped til Started.

### Ny test

Jeg gjennomførte en ny test fra CLIENT01.

- TcpTestSucceeded: True.
- Default Web Site: Started.
- Nettsiden og backend fungerte igjen.
- Backend viste 4 supportsaker fra databasen.

### Før og etter

| Kontroll | Før | Etter |
|---|---|---|
| DNS | Fungerer | Fungerer |
| Default Web Site | Stopped | Started |
| TCP port 80 | False | True |
| Backend | Utilgjengelig | Fungerer |

### Konklusjon

Jeg gjennomførte systematisk feilsøking ved å undersøke DNS, nettverk, port 80 og IIS.

Testene viste at årsaken var at Default Web Site var stoppet. Etter at nettstedet ble startet, fungerte webserveren og backend igjen.

Jeg løste problemet uten å endre DNS, brannmur, Active Directory eller SQL Server.

Feilscenarioet var selvlaget og kontrollert. Årsaken var derfor kjent på forhånd, men øvelsen demonstrerer metoden for systematisk feilsøking.

**Status: Kontrollert feilscenario gjennomført og løst.**

## Sjekkpunkt H – restart, endringstest og avslutning

### Feil etter omstart

Etter omstart av SERVER01 kunne ikke CLIENT01 starte. Hyper-V viste feilkoden 0x8007000E på grunn av utilstrekkelig tilgjengelig minne.

Jeg undersøkte minnebruken i Task Manager og fant at 81 % av RAM var i bruk. Microsoft Edge brukte omtrent 2,96 GB RAM.

Jeg lukket Microsoft Edge for å frigjøre minne og forsøkte å starte CLIENT01 på nytt.

Resultat: CLIENT01 startet som forventet, uten endringer i Hyper-V-konfigurasjonen.

## Kontroll av DNS og domenepålogging etter omstart

<img width="1056" height="921" alt="image" src="https://github.com/user-attachments/assets/24968b44-c5b4-46a3-ac39-391351e64a3c" />

Jeg logget på CLIENT01 med domenebrukeren FJORDTEK\support01.

Jeg brukte whoami, nslookup og nltest for å kontrollere domenepålogging, DNS og kontakt med domenekontrolleren.

Alle testene var vellykkede. CLIENT01 fant SERVER01 med IP-adressen 192.168.1.104.

Resultat: DNS og domenekontakt fungerer som forventet etter omstart.

## Kontroll av filtilgang etter omstart

<img width="1070" height="913" alt="image" src="https://github.com/user-attachments/assets/c7d49721-07cc-4c45-8339-1839b40ae905" />
Jeg logget inn på CLIENT01 som support01 og åpnet den delte mappen på SERVER01.

Jeg opprettet en tekstfil i Test-Support01, skrev inn tekst, lagret filen og åpnet den på nytt.

Resultat: Lese- og skrivetilgang fungerer etter omstart av SERVER01.

## GPO-resultat etter omstart

<img width="1074" height="906" alt="image" src="https://github.com/user-attachments/assets/6b670af9-bb7d-436d-b3a0-a5fc6d81dbf1" />

Jeg kontrollerte gruppepolicy på CLIENT01 med kommandoen gpresult /r /scope computer.

Resultatet viste at både GPO-CLIENT01-Sikkerhet og Default Domain Policy fortsatt var anvendt etter omstart av SERVER01.

Status: Godkjent.

### Resultat etter omstart

Etter kontrollert omstart av SERVER01 ble DNS, domenepålogging, filtilgang, GPO, IIS og SQL Server kontrollert.

Under testen oppdaget jeg at Default Web Site i IIS ikke startet automatisk. Jeg endret `serverAutoStart` fra False til True og startet nettsiden manuelt.

Etter reparasjonen fungerte nettsiden fra CLIENT01, og backend viste 4 supportsaker fra databasen.

Automatisk oppstart er aktivert, men er ikke verifisert med en ny omstart.

Alle de påkrevde funksjonskontrollene er gjennomført.

## Steg 2 – Endringstest

Jeg har laget en testliste for å kontrollere de nye tjenestene og endringene fra uke 2.

| Test | Forventet resultat | Faktisk resultat |
|---|---|---|
| ER-modell og databasestruktur | Databasen samsvarer med ER-modellen. | Fire tabeller med primærnøkler og fremmednøkler ble opprettet. |
| IIS fra CLIENT01 | Nettsiden support.fjordtek.test åpnes. | Nettsiden fungerer etter reparasjon av IIS. |
| SQL JOIN | Spørringen viser sammenhengen mellom tabellene. | JOIN-spørringen viste riktige kunder, ansatte, kategorier og supportsaker. |
| Integrasjon med AD og IIS | Supportbrukere får tilgang, mens uvedkommende avvises. | support01 fikk tilgang, mens adm02 ble avvist under testen. |
| Backend og SQL Server | Backend henter informasjon fra databasen. | Nettsiden viste 4 supportsaker. |
| Restart og helsesjekk | Grunnmiljøet og de nye tjenestene fungerer etter omstart. | DNS, AD, filtilgang, GPO og SQL fungerte. IIS fungerte etter reparasjon. |
| SQL-nettverkstilgang | Autoriserte brukere kan koble til SQL Server fra CLIENT01. | support01 fikk tilgang og SQL-spørringen returnerte 3. adm02 ble avvist. |
| Feilsøkingscase | Feilen identifiseres, repareres og testes på nytt. | Default Web Site var stoppet. Etter oppstart fungerte nettsiden og backend igjen. Feilscenarioet var selvlaget. |

### Avvik og reparasjon

Etter omstart startet ikke Default Web Site automatisk. Jeg fant at `serverAutoStart` var satt til False. Jeg endret verdien til True og startet nettsiden manuelt.

Nettsiden og backend fungerte etter reparasjonen. Automatisk oppstart er ikke kontrollert med en ny omstart.

## Steg 3 – Oppdatering av dokumentasjonen

Jeg har brukt dokumentasjonen fra uke 49 som grunnlag og oppdatert den med ER-diagram, kravspesifikasjon, IIS, DNS, autentisering, SQL Server, databasestruktur og nettverkstilgang.

Jeg har også dokumentert begge integrasjonssporene, feilsøking, reparasjoner, restart og sluttkontroll.

Grunnmiljøet er beholdt, og de nye tjenestene fungerer etter reparasjon. 










































