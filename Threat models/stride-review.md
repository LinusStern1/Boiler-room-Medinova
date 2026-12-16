# STRIDE Review – MediNova patientportal

| | |
|---|---|
| **Version** | v0.1 (workshop 16/12) |
| **Ansvarig för analys** | |
| **Peer reviewer (annan grupp)** | |
| **Senast uppdaterad** | |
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
| DF-1 Patientinloggning | |
| DF-3 Visa laboratoriesvar | |
| | |

### 1.3 Assets som ska skyddas
| Asset | Typ (PU / hälsodata / tillgänglighet / annat) | Varför viktig för MediNova |
|---|---|---|
| Patientens inloggningsuppgifter | | |
| Autentiseringstoken / session | | |
| Laboratoriesvar | Hälsodata (känsliga PU) | |
| | | |

### 1.4 Antaganden och constraints
| ID | Antagande / constraint | Stöd (fakta/källa) eller "ej bekräftat" | Förd till A/E/U? |
|---|---|---|---|
| A-01 | | | ☐ |
| A-02 | | | ☐ |

---

## 2. Element-inventering (från DFD)

**Elementtyp:** EE = External entity · P = Process · DS = Data store · DF = Data flow · TB = Trust boundary · EHR = Electronic Health Record (elektronisk patientjournal) · IdP = Identity Provider (identitetsleverantör)

### DF-1 Patientinloggning
| Ref | Element | Typ | Data som hanteras | Protokoll | Trust boundary passeras? | Känt eller antaget? |
|---|---|---|---|---|---|---|
| E1 | Patient | EE | Användarnamn, lösenord | – | | |
| E2 | Patientportal | P | | | | |
| E3 | Identity provider (IdP) | P | | | | |
| E4 | Användarkontodatabas | DS | | | | |
| F1.1 | Patient → Portal: credentials | DF | | ? | | |
| F1.2 | Portal → IdP: authentication request | DF | | ? | | |
| F1.3 | IdP → DB: credential check | DF | | ? | | |
| F1.4 | DB → IdP: verification result | DF | | ? | | |
| F1.5 | IdP → Portal: authentication token | DF | | ? | | |
| F1.6 | Portal → Patient: login confirmation | DF | | ? | | |

### DF-2 Visa laboratoriesvar
| Ref | Element | Typ | Data som hanteras | Protokoll | Trust boundary passeras? | Känt eller antaget? |
|---|---|---|---|---|---|---|
| E1 | Patient (autentiserad) | EE | | – | | |
| E2 | Patientportal | P | | | | |
| E5 | EHR-system | P | | | | |
| E6 | Labb-/EHR-databas | DS | | | | |
| F2.1 | Patient → Portal: request lab results | DF | | ? | | |
| F2.2 | Portal → EHR: request | DF | | ? | | |
| F2.3 | EHR → DB: retrieve lab data | DF | | ? | | |
| F2.4 | DB → EHR: results | DF | | ? | | |
| F2.5 | EHR → Portal: results (*om authorised*) | DF | | ? | | |
| F2.6 | Portal → Patient: display | DF | | ? | | |

### Trust boundaries
| ID | Gräns mellan | Var i flödet (ref) | Vad förändras (identitet / information / tillit) | Bekräftad i modellen? |
|---|---|---|---|---|
| TB-1 | | | | ☐ |
| TB-2 | | | | ☐ |

**Viktiga unknowns att ta ställning till:**
- Var sker **auktorisationen** i DF-2: i portalen, i EHR eller båda? (Data flows-dokumentet säger bara "assuming the request is authorised".)
- Är IdP intern eller en extern leverantör?
- Vilka protokoll används på flödena?

---

## 3. STRIDE-matris per element

Vilka kategorier som brukar vara relevanta per elementtyp: **EE** S, R · **P** S, T, R, I, D, E · **DS** T, R, I, D · **DF** T, I, D.
Markera med `x` där ni ser ett plausibelt hot, och ange kandidat-ID (se avsnitt 4). Lämna tomt om ni inte ser något, och skriv `n/a` med kort motivering om kategorin inte är relevant.

| Ref | Element | S | T | R | I | D | E | Kommentar |
|---|---|---|---|---|---|---|---|---|
| E1 | Patient | | – | | – | – | – | |
| E2 | Patientportal | | | | | | | |
| E3 | IdP | | | | | | | |
| E4 | Användarkontodatabas | – | | | | | – | |
| E5 | EHR-system | | | | | | | |
| E6 | Labb-/EHR-databas | – | | | | | – | |
| F1.1–F1.6 | Inloggningsflöden | – | | – | | | – | |
| F2.1–F2.6 | Labbsvarsflöden | – | | – | | | – | |

---

## 4. Kandidathot (brainstorm)

Startfrågorna kommer från Data flows-dokumentet. Kategorin i kolumnen är en *förslag*, så motivera eller ändra den.

| Kand-ID | Startfråga / idé | Element (ref) | Möjlig STRIDE | Plausibel enligt fakta? | Gå vidare? |
|---|---|---|---|---|---|
| C-01 | Någon stjäl en patients lösenord | E1, F1.1 | S | | ☐ |
| C-02 | En angripare utger sig för att vara IdP | E3, F1.5 | S | | ☐ |
| C-03 | Någon manipulerar autentiseringssvaret | F1.4, F1.5 | T (→ S/E) | | ☐ |
| C-04 | IdP blir otillgänglig | E3 | D | | ☐ |
| C-05 | Åtkomst till en annan patients konto | E2, E3 | S / E | | ☐ |
| C-06 | Patient ändrar patient-ID i requesten | F2.1, F2.2 | E / I | | ☐ |
| C-07 | Någon ändrar laboratoriesvar | E6, F2.3–F2.5 | T | | ☐ |
| C-08 | Obehörig fångar upp labbsvar i transit | F2.5, F2.6 | I | | ☐ |
| C-09 | EHR blir otillgängligt | E5 | D | | ☐ |
| C-10 | Hur vet systemet att patienten får se just dessa svar? | E2, E5 | E | | ☐ |
| C-11 | *Repudiation:* kan en åtkomst till labbsvar förnekas (saknas loggning av vem som såg vad)? | E2, E5 | R | | ☐ |
| C-12 | | | | | ☐ |

> Inga av startfrågorna handlar om **Repudiation**, så C-11 är tillagd för att ni ska ta ställning till den kategorin.

---

## 5. Prioritering: tre threats som går vidare

| Prio | Kand-ID → Threat ID | Kort titel | Varför prioriterad (patient / information / verksamhet) |
|---|---|---|---|
| 1 | → T-01 | | |
| 2 | → T-02 | | |
| 3 | → T-03 | | |

---

## 6. Threat records

> Kopiera blocket för varje threat. Fullständiga records kan också flyttas till `threat-records.md`.
> Kursens tips: i första omgången kan ni fylla i scenarierna och vänta med STRIDE-kategori och control. Fyll i dem efter diskussionen.

### T-01: *[kort titel]*

| Fält | Innehåll |
|---|---|
| **Threat ID** | T-01 |
| **Component or data flow** | *Ref från avsnitt 2, t.ex. F2.2 Portal → EHR* |
| **STRIDE category** | |
| **Motivering för kategorin** | *Varför denna kategori och inte en annan?* |
| **Threat scenario** | *En specifik händelse: vem gör vad, mot vilket mål.* |
| **Attack path / prerequisites** | *Steg för steg, och vad som måste vara sant för att det ska fungera.* |
| **Potential consequence** | *C / I / A, patient, vårdverksamhet.* |
| **Proposed control** | |
| **Varför controlen adresserar scenariot** | *Minskar den sannolikhet eller konsekvens för just detta scenario?* |
| **Assumptions and unknowns** | *Vad är inte bekräftat? Ange A/E/U-ID.* |
| **Källa / underlag** | *Systemmodell, fakta, AI-förslag (verifierat?)* |

### T-02: *[kort titel]*

| Fält | Innehåll |
|---|---|
| **Threat ID** | T-02 |
| **Component or data flow** | |
| **STRIDE category** | |
| **Motivering för kategorin** | |
| **Threat scenario** | |
| **Attack path / prerequisites** | |
| **Potential consequence** | |
| **Proposed control** | |
| **Varför controlen adresserar scenariot** | |
| **Assumptions and unknowns** | |
| **Källa / underlag** | |

### T-03: *[kort titel]*

| Fält | Innehåll |
|---|---|
| **Threat ID** | T-03 |
| **Component or data flow** | |
| **STRIDE category** | |
| **Motivering för kategorin** | |
| **Threat scenario** | |
| **Attack path / prerequisites** | |
| **Potential consequence** | |
| **Proposed control** | |
| **Varför controlen adresserar scenariot** | |
| **Assumptions and unknowns** | |
| **Källa / underlag** | |

<details>
<summary>Exempel från kursens mall</summary>

**T-01:** An attacker with a valid patient account manipulates a request to retrieve another patient's lab results. If the backend does not verify authorisation for the requested record, confidential health information could be disclosed.
**Proposed control:** perform server-side object-level authorisation checks for every request.
</details>

---

## 7. Peer review

**Granskare:** ______  **Datum:** ______

| Kriterium | T-01 | T-02 | T-03 |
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
| T-01 | | | Öppen / Åtgärdad / Avvisad (motivera) |
| T-02 | | | |
| T-03 | | | |

---

## 8. Spårbarhet och nästa steg

| Threat | → Risk ID (Risk Register v1) | Nya A/E/U-poster | AI-förslag använt? (ref AI-use log) |
|---|---|---|---|
| T-01 | R-01 | | ☐ Ja ☐ Nej |
| T-02 | R-02 | | ☐ Ja ☐ Nej |
| T-03 | R-03 | | ☐ Ja ☐ Nej |

**Inför torsdagen (risk):** Varje threat ovan ska kunna bli en risk med Likelihood × Impact (1–5), owner, treatment och preliminär residual risk.