# Reading Guide
**Statusvärden**

| Open | In Progress | Verified | Rejected | Closed |
|---|---|---|---|---|
| Obehandlad | Aktiv kontroll | Bekräftad | Avfärdad | Hanterad och spårad |

**Säkerhetsgrad**
**Hög:** direkt och verifierbar källa. **Medel:** rimligt stöd men viss osäkerhet. **Låg:** indirekt stöd eller väsentliga luckor.

```text
Definition of Done: En post får stängas först när utfallet
är dokumenterat, relaterade artefakter har uppdaterats
och källa eller beslut kan följas i efterhand.
```
## Master Logg
| ID | TYP | Påstående / fråga | Källa eller grund | koppling | Säkerhet | Påverkan om fel / obesvarad | Ägare | Nästa steg | Status / datum |
|---|---|---|---|---|---|---|---|---|---|
| M-001 | Antagande | Endast behörig personal har tillgång till interna system. | GDPR, Patient-klient konfidense | A-003 | Hög | Patient information kan läsasa av obehöriga. | Simon | - | Closed - Företaget följer GDPR och använder two-step för extra säkerhet. / 12/7/2026 |


## Antagnings Logg
| Assumption ID | Antagande | Grund / relaterad evidens | Säkerhet | Konsekvens om fel | Verifieringsmetod | Ägare / status |
|---|---|---|---|---|---|---|
| A-001 | Journaler och loggar finns på plats | GDPR, Fakta om betalning system är externt men nämner inte loggar. | Hög | Patient och känslig information kan nås av fel personer. | klientfråga och avtal | Ibrahim - Open |
| A-002 | Det finns en intern IT admin | mellan-stort företag med 60 anställda | Med | Fel person kontaktas. | klientfråga. | Linus - Open |
| A-003 | Endast behörig personal har tillgång till interna system. | GDPR, Patient-klient konfidense | Med | Obehörig personal får tillgång till information. | Klientfråga. | Simon - Closed |

## Evidens logg
| Evidens ID | Observation | Källa / plats  | Insamlad av / datum | Tillförlitlighet | Relaterade ID  | Kommentar |
|---|---|---|---|---|---|---|
| E-001 | Delvis outsourcad IT | MediNova IT information | 12/7/2026 | Hög | - | IT är outsourcad till viss del från MediNova enligt HR och nedskriven information. |
| E-002 | Begränsad intern kapacitet | MediNova documentation | 12/7/2026 | Hög | - | Med begränsad intern kapacitet kan vi inte föruslå eller begära att de ökar sina interna loggar eller sparar fler filer internt. |
| E-003 | Microsoft 365 används | MediNova Documentation | 12/7/2026 | Hög | - | Efter som de använder sig av Microsofts 365 kan vi föruslå microsoft relaterade programvaror för enklare intigrering med nuvarande system. |

## Unknowns-logg
| Unknown ID | Fråga / informationslucka | Varför svaret behövs | Prioritet | Informationsägare / källa | Deadline | Utfall / relaterad evidens |
|---|---|---|---|---|---|---|
| U-001 | Vad loggas? | Olika typer av information har olika säkerhets klassningar. | Med | MediNova | * | M-001, |


# Veckovis Review
- [ ] Vilka nya evidensposter har tillkommit och vilka tidigare slutsatser påverkas?
- [ ] Vilka antaganden har verifierats, avfärdats eller behöver revideras?
- [ ] Vilka unknowns blockerar analys eller beslut?
- [ ] Vilken post har högst kombination av påverkan och osäkerhet?
- [ ] Vilka risker, beslut eller åtgärder behöver uppdateras i det levande dokumentet?
- [ ] Kan en utomstående följa kedjan från källa till slutsats?
