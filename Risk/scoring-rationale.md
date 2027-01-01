# Scoring rationale – Risk Register v1

**Status:** Förslag, ej godkänt av gruppen.  
**Modell:** Likelihood × Impact, 1–5 (Studieguide Preparation II, avsnitt 8). Poängen är till för prioritering, inte en objektiv mätning.  
**ID:** E/A/U-nummer hänvisar till den [centrala loggen](../Living%20document/assumptions-evidence-unknowns.md), inte till `data-flows.md`.

| Prio | Risk | Threat | L | I | Score | Priority | Residual |
|---|---|---|---|---|---|---|---|
| 1 | R-01 Labbsvar ändras obehörigt | T-04 (Tampering) | 3 | 5 | 15 | High | 2 × 5 = 10 High |
| 2 | R-02 Patientinloggning kan inte styrkas | T-03 (Repudiation) | 3 | 3 | 9 | Moderate | 3 × 2 = 6 Moderate |
| 3 | R-03 Patientportalen överbelastas | T-05 (Denial of Service) | 3 | 3 | 9 | Moderate | 2 × 3 = 6 Moderate |

R-02 och R-03 har samma score. R-02 går före eftersom klienten redan uppger obehörig åtkomst och intrång (E-019, E-020), medan inget tidigare överbelastningsangrepp är känt.

## R-01 Labbsvar ändras obehörigt

**Likelihood 3.** Talar för: klienten uppger intrång i patientjournal (E-020) och obehörig åtkomst (E-019), och HR får misstänkta meddelanden (E-030). Talar emot: angriparen behöver ett konto med skrivbehörighet, och MFA uppges finnas (E-007). Inget visar att ett labbsvar faktiskt har ändrats. Därför 3, inte 4.

**Impact 5.** Ett felaktigt provsvar är direkt underlag för medicinska beslut och kan skada en patient allvarligt. Dessutom möjlig personuppgiftsincident, utredning av andra svar och skadat förtroende. Patientsäkerheten avgör att det blir 5.

**Residual 2 × 5.** Likelihood sjunker till 2 om behörigheter och MFA verifierats. Impact ligger kvar på 5 eftersom ett ändrat svar kan hinna användas innan loggen granskas. Risken är fortfarande High och behöver ett medvetet beslut av ägaren.

**Vad ändrar bedömningen?** Upp till 4: intrånget i E-020 gällde ett konto med skrivbehörighet, eller leverantören har bred skrivåtkomst utan MFA. Ner till 2: behörighetslista visar få konton, MFA är bekräftad och ändringar granskas.

## R-02 Patientinloggning kan inte styrkas

**Likelihood 3.** Talar för: obehörig åtkomst och intrång uppges redan ha skett (E-019, E-020), så behovet av att styrka en inloggning är realistiskt. Talar emot: SIEM finns i diagrammet och inloggningen kan vara stark (A-010). Loggningen är helt okänd, därför mittvärdet 3.

**Impact 3.** Ger tvister och gör det svårt att utreda en personuppgiftsincident och bedöma anmälan till IMY. Scenariot röjer eller ändrar ingen vårddata i sig, därför 3 och inte 4–5.

**Residual 3 × 2.** Förnekade inloggningar kan fortfarande ske lika ofta (3), men kan utredas (impact 2). Måste verifieras: att loggarna är kompletta och inte kan ändras.

**Vad ändrar bedömningen?** Upp: inloggningar loggas inte alls, eller leverantören kan radera loggar. Ner: skyddade loggar med användar-ID, tid och källa kan visas upp, och inloggning sker med e-legitimation.

## R-03 Patientportalen överbelastas

**Likelihood 3.** Talar för: portalen nås från internet och angreppet kräver inget konto. Talar emot: en WAF finns i modellen, och det finns ingen uppgift om tidigare angrepp. Skyddet är okänt, därför 3.

**Impact 3.** Patienter når inte bokning och provsvar, och intäkter och förtroende påverkas. Ingen data röjs eller ändras, och inget visar att personalens journalåtkomst stoppas. Därför 3. Uppgiften om 48 timmar (E-012) är osäker och används inte som grund.

**Residual 2 × 3.** Likelihood sjunker till 2 när skyddet är på plats och testat. En stor DDoS kan ändå slå ut portalen, så impact är kvar på 3.

**Vad ändrar bedömningen?** Upp: skydd saknas helt, avbrott har redan skett, eller vården stannar när portalen är nere. Ner: leverantören kan visa testat skydd och bokning fungerar via telefon.

## Gruppens beslut

| Namn | R-01 | R-02 | R-03 | Kommentar / datum |
|---|---|---|---|---|
| Simon | | | | |
| Ibrahim | | | | |
| Aloumar | | | | |
| Linus | | | | |
| Naqawi | | | | |
