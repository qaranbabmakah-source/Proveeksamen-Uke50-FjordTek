<img width="2555" height="1346" alt="image" src="https://github.com/user-attachments/assets/c3a9efda-f382-47f9-8add-df0c522536eb" />## Prøveeksamen uke 50 – Web, database, integrasjon og selvstendig drift av FjordTek-servermiljø.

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






