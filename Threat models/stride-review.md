# STRIDE Review – MediNova patientportal
 
| | |
|---|---|
| **Version** | v1.1 (utkast för peer review) |
| **Ansvarig för analys** | Simon |
| **Peer reviewer (annan grupp)** | |
| **Senast uppdaterad** | 2026-12-27 |
| **Länkar** | [Data flows](../Diagrams/data-flows.md) · [System context](../Diagrams/system-context.md) · [Threat records](threat-records.md) · [A/E/U](../Living%20document/assumptions-evidence-unknowns.md) · [AI-use log](../Ai/Ai-usage.md) |
 
> **Arbetsregel:** Skriv bara det som går att stödja i systemmodellen eller i etablerade MediNova-fakta. Allt annat är ett *assumption* eller *unknown* och förs in i A/E/U, inte skrivs som fakta.
 
---
 
## 1. Förberedelser: syfte, scope och antaganden
 
### 1.1 Syfte
*Varför gör vi den här analysen?*
 
Analysen skapar en bild av hot och vad vi ser så vi kan föruslå åtgärder för problem med hjälp av Stride.
 
### 1.2 Scope
| Ingår | Ingår inte |
|---|---|
| DF-1 Patientinloggning | Microsoft 365 och e-post |
| DF-2 Visa laboratoriesvar | Betaltjänst och bokning som egna flöden |
| Patientportal, WAF, IdP, EHR och patient data repository | Diagnostikutrustning, 1177 och Försäkringskassan |
| | Backup, nyckelhantering och personalens egna flöden |
 
**Begränsning:** T-04 bygger på ett personal- eller leverantörskonto, men personalens åtkomst till journalsystemet finns inte som eget flöde i modellen.
 
### 1.3 Assets som ska skyddas
| Asset | Typ (PU / hälsodata / tillgänglighet / annat) | Varför viktig för MediNova |
|---|---|---|
| Patientens inloggningsuppgifter | PU | Ger åtkomst till patientens konto |
| Autentiseringstoken / session | PU / annat | Den som har en giltig session kan agera som patienten |
| Laboratoriesvar | Hälsodata (känsliga PU) | Underlag för medicinska beslut |
| Patientportalen | Tillgänglighet | Patienternas väg till bokning och provsvar |
 
### 1.4 Antaganden och constraints
| ID | Antagande / constraint | Stöd (fakta/källa) eller "ej bekräftat" | Förd till A/E/U? |
|---|---|---|---|
| A-002 | Journalsystemet ligger i MediNovas interna nät | E-008 (klientuppgift), E-033 (nätverksdiagram) | ☑ |
| A-010 | Patienter identifieras med BankID eller annan e-legitimation | Ej bekräftat (U-015) | ☑ |
| – | Stegen i DF-1 och DF-2 följer kursens undervisningsmodell | Ej bekräftat | ☐ |
| – | Inloggning använder cookies/token med 30 minuters session | E-031, E-032 (uppgift från IT-ansvarig) | ☑ |
 
---
 
## 2. Element-inventering (från DFD)
 
**Elementtyp:** EE = External entity · P = Process · DS = Data store · DF = Data flow · TB = Trust boundary · EHR = Electronic Health Record (elektronisk patientjournal) · IdP = Identity Provider (identitetsleverantör)
 
### DF-1 Patientinloggning
| Ref | Element | Typ | Data som hanteras | Protokoll | Trust boundary passeras? | Känt eller antaget? |
|---|---|---|---|---|---|---|
| E1 | Patient | EE | Inloggningsuppgifter (metod okänd, U-015) | – | – | Känt |
| E2 | Patientportal | P | Inloggningsuppgifter, token/session | – | – | Känt |
| E3 | Identity provider (AD/Entra ID) | P | Identitet, token | – | – | Känt (E-033) |
| E7 | Reverse proxy / WAF | P | Trafik mellan portal och internt nät | – | – | Känt (E-033) |
| F1.1 | Patient → Portal: credentials | DF | Inloggningsuppgifter | Okänt | TB-1 | Antaget |
| F1.2 | Portal → IdP (via WAF): authentication request | DF | Inloggningsuppgifter | Okänt | TB-2 | Antaget |
| F1.5 | IdP → Portal (via WAF): token | DF | Token | Okänt | TB-2 | Antaget (jfr E-031) |
| F1.6 | Portal → Patient: login confirmation | DF | Session/cookie | Okänt | TB-1 | Antaget |
 
*Numren F1.3 och F1.4 används inte: modellen visar ingen separat kontodatabas.*
 
### DF-2 Visa laboratoriesvar
| Ref | Element | Typ | Data som hanteras | Protokoll | Trust boundary passeras? | Känt eller antaget? |
|---|---|---|---|---|---|---|
| E1 | Patient (autentiserad) | EE | Begäran om labbsvar | – | – | Känt |
| E2 | Patientportal | P | Token, labbsvar | – | – | Känt |
| E5 | EHR-system | P | Hälsodata | – | – | Känt |
| E6 | Patient data repository | DS | Hälsodata, labbsvar | – | – | Känt (labbsvar här: antaget) |
| F2.1 | Patient → Portal: request lab results | DF | Begäran, token | Okänt | TB-1 | Antaget |
| F2.2 | Portal → EHR (via WAF): request | DF | Patient-ID, begäran | Okänt | TB-2 | Antaget |
| F2.3 | EHR → Repository: retrieve lab data | DF | Patient-ID | Okänt | Nej | Antaget |
| F2.4 | Repository → EHR: results | DF | Labbsvar | Okänt | Nej | Antaget |
| F2.5 | EHR → Portal (via WAF): results (om behörig) | DF | Labbsvar | Okänt | TB-2 | Antaget |
| F2.6 | Portal → Patient: display | DF | Labbsvar | Okänt | TB-1 | Antaget |
 
### Trust boundaries
| ID | Gräns mellan | Var i flödet (ref) | Vad förändras (identitet / information / tillit) | Bekräftad i modellen? |
|---|---|---|---|---|
| TB-1 | Internet och DMZ | F1.1, F1.6, F2.1, F2.6 | Obetrodd användare når publik tjänst, identiteten måste verifieras | ☑ |
| TB-2 | DMZ och internt nät | F1.2, F1.5, F2.2, F2.5 | Publik zon når identitets- och patientdata | ☑ |
| TB-3 | Management network och internt nät | IT-leverantörens administration | Högre behörighet än vanliga användare (U-001) | ☑ |
 
**Viktiga unknowns att ta ställning till:**
- Var sker **auktorisationen** i DF-2: i portalen, i EHR eller båda?
- Drivs IdP av MediNova eller av en extern leverantör?
- Vilka protokoll används på flödena?
 
---
 
## 3. STRIDE-matris per element
 
Vilka kategorier som brukar vara relevanta per elementtyp: **EE** S, R · **P** S, T, R, I, D, E · **DS** T, R, I, D · **DF** T, I, D.
Markera med `x` där ni ser ett plausibelt hot, och ange kandidat-ID (se avsnitt 4). Lämna tomt om ni inte ser något, och skriv `n/a` med kort motivering om kategorin inte är relevant.
 
| Ref | Element | S | T | R | I | D | E | Kommentar |
|---|---|---|---|---|---|---|---|---|
| E1 | Patient | C-01 | – | T-03 | – | – | – | |
| E2 | Patientportal | C-05 | | T-03, C-11 | C-06 | T-05 | C-05, C-10 | |
| E3 | IdP | C-02 | | T-03 | | C-04 | C-05 | |
| E7 | Reverse proxy / WAF | | | | | T-05 | | |
| E5 | EHR-system | | T-04 | C-11 | C-06 | C-09 | C-10 | |
| E6 | Patient data repository | – | T-04 | | C-06 | C-09 | – | |
| F1.1–F1.6 | Inloggningsflöden | – | C-03 | – | C-01 | T-05 | – | |
| F2.1–F2.6 | Labbsvarsflöden | – | C-07 | – | C-08 | T-05 | – | |
 
---
 
## 4. Kandidathot (brainstorm)
 
Startfrågorna kommer från Data flows-dokumentet. Kategorin i kolumnen är en *förslag*, så motivera eller ändra den.
 
| Kand-ID | Startfråga / idé | Element (ref) | Möjlig STRIDE | Plausibel enligt fakta? | Gå vidare? |
|---|---|---|---|---|---|
| C-01 | Någon stjäl en patients lösenord | E1, F1.1 | S | Ja, portalen har inloggning; metod okänd (U-015) | ☐ |
| C-02 | En angripare utger sig för att vara IdP | E3, F1.5 | S | Osäkert, IdP-kopplingen är inte känd | ☐ |
| C-03 | Någon manipulerar autentiseringssvaret | F1.5 | T (→ S/E) | Osäkert, protokoll okänt | ☐ |
| C-04 | IdP blir otillgänglig | E3 | D | Ja, inloggningen beror på IdP | ☐ |
| C-05 | Åtkomst till en annan patients konto | E2, E3 | S / E | Ja, jfr E-019 | ☐ |
| C-06 | Patient ändrar patient-ID i requesten | F2.1, F2.2 | E / I | Ja, om behörighet inte kontrolleras per begäran (U-005) | ☐ |
| C-07 | Någon ändrar laboratoriesvar | E6, F2.3–F2.5 | T | Ja, jfr E-020; vem som kan ändra är okänt (U-022) | ☑ |
| C-08 | Obehörig fångar upp labbsvar i transit | F2.5, F2.6 | I | Osäkert, kryptering okänd | ☐ |
| C-09 | EHR blir otillgängligt | E5, E6 | D | Ja, orsak och skydd okända | ☐ |
| C-10 | Hur vet systemet att patienten får se just dessa svar? | E2, E5 | E | Ja, auktorisationen är okänd (U-005) | ☐ |
| C-11 | *Repudiation:* kan en åtkomst till labbsvar förnekas (saknas loggning av vem som såg vad)? | E2, E5 | R | Ja, loggningen är okänd (U-007) | ☐ |
| C-12 | Portalen överbelastas (DDoS / slowloris) | E2 | D | Ja, portalen nås från internet; befintligt skydd okänt (U-020) | ☑ |
 
---
 
## 5. Prioritering: tre threats som går vidare
 
| Prio | Kand-ID → Threat ID | Kort titel | Varför prioriterad (patient / information / verksamhet) |
|---|---|---|---|
| 1 | C-07 → T-04 | Labbsvar ändras obehörigt | Patientsäkerhet: felaktigt svar kan ge fel diagnos eller behandling |
| 2 | Ny (jfr C-11) → T-03 | Inloggning kan inte styrkas | Försvårar utredning av obehörig åtkomst och intrång (E-019, E-020) |
| 3 | C-12 → T-05 | Portalen överbelastas | Patienter kan inte logga in eller se provsvar |
 
---
 
## 6. Threat records
 
De fullständiga posterna för T-03, T-04 och T-05 finns i [threat-records.md](threat-records.md).
 
---
 
## 7. Peer review
 
**Granskare:** ______  **Datum:** ______
 
| Kriterium | T-03 | T-04 | T-05 |
|---|---|---|---|
| Scenariot beskriver vad en attacker eller obehörig användare kan göra | ☐ | ☐ | ☐ |
| Threaten är plausibel utifrån etablerade MediNova-fakta | ☐ | ☐ | ☐ |
| Threaten går att peka ut i systemdiagrammet | ☐ | ☐ | ☐ |
| Attack path / prerequisites är begripliga | ☐ | ☐ | ☐ |
| Konsekvensen för patient, information eller verksamhet framgår | ☐ | ☐ | ☐ |
| STRIDE-kategorin passar och kan försvaras | ☐ | ☐ | ☐ |
| Inga påhittade tekniska detaljer | ☐ | ☐ | ☐ |
| Controlen minskar sannolikhet eller konsekvens för just detta scenario | ☐ | ☐ | ☐ |
 
### Feedback och åtgärd
| Threat | Feedback från granskare | Gruppens åtgärd | Status |
|---|---|---|---|
| T-03 | Väntar på granskning | | Öppen |
| T-04 | Väntar på granskning | | Öppen |
| T-05 | Väntar på granskning | | Öppen |
 
---
 
## 8. Spårbarhet och nästa steg
 
| Threat | → Risk ID (Risk Register v1) | Nya A/E/U-poster | AI-förslag använt? (ref AI-use log) |
|---|---|---|---|
| T-04 | R-01 | U-022, U-023 | ☑ Ja ☐ Nej (Linus, logg saknas) |
| T-03 | R-02 | U-019 | ☑ Ja ☐ Nej (Simon, 2026-12-16) |
| T-05 | R-03 | U-020, U-021 | ☐ Ja ☐ Nej (bekräftas av Ibrahim) |
 
**AI-stöd i detta dokument:** Utkastet till avsnitt 1–5 och 8 är framtaget med Claude 2026-12-27 och ska kontrolleras och föras in i AI-use log.
 
**Inför torsdagen (risk):** Varje threat ovan ska kunna bli en risk med Likelihood × Impact (1–5), owner, treatment och preliminär residual risk.
