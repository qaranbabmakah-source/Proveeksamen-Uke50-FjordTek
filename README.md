<img width="2538" height="1352" alt="image" src="https://github.com/user-attachments/assets/5e91c66b-54fd-4d01-aff0-0b31856b5326" /><img width="2538" height="1352" alt="image" src="https://github.com/user-attachments/assets/476cae7f-584a-456d-9c0e-f10099033d61" /># Proveeksamen-Uke50-FjordTek
## Prøveeksamen uke 50 – Web, database, integrasjon og selvstendig drift av FjordTek-servermiljø.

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




