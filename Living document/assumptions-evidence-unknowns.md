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

## Antagnings Logg
| Assumption ID | Antagande | Grund / relaterad evidens | Säkerhet | Konsekvens om fel | Verifieringsmetod | Påverkan om fel / obesvarad | Ägare / status |
|---|---|---|---|---|---|---|---|
|A-001|IT-leverantören har adminbehörighet i MediNovas system.|E-005, E-006|Medel|Vi ritar fel gräns mellan MediNova och leverantören.| Fråga klienten och be att få se avtal eller behörighetslista (U-001). |  |  |
| A-002 |"Lagras lokalt" betyder att journalsystemet körs på en server hos MediNova.  | E-008, E-009 | låg | Journaldata kan ligga hos en leverantör eller i molnet, och då blir dataflödena fel.  | Fråga var servern står och vem som driftar den (U-003). |  |
|A-003  |Personalen loggar in i journalsystemet med säkerhetskort och lösenord.  | Gruppens gissning före klientsvaren. Kan krocka med E-007. |låg | Vi beskriver fel inloggning i dataflödet. |Be klienten beskriva en inloggning steg för steg (U-005).  |  |
|A-004  |Portalen som externa partner använder är samma som patientportalen.  | E-002, E-011 | låg |Vi missar ett system eller blandar ihop patienters och partners åtkomst. | Fråga vilken portal som avses (U-004). |  |
|  A-005 |Journal-, boknings- och betalsystem är de mest verksamhetskritiska tjänsterna.  | Gruppens bedömning, E-013 | Medel | Vi prioriterar fel tillgångar. | Låt klienten rangordna tjänsterna (U-002). |  |
| A-006 |Den externa betaltjänsten hanterar alla kortuppgifter.  | E-005, E-009 |låg  | Kortuppgifter kan finnas hos MediNova utan att vi räknar med det. | Be klienten beskriva en betalning steg för steg (U-010). |  |

## Evidens logg
| Evidens ID | Observation | Källa / plats  | Insamlad av / datum | Tillförlitlighet | Relaterade ID  | Kommentar |
|---|---|---|---|---|---|---|
| E-001 | MediNova är en svensk specialistvårdgivare med cirka 60 medarbetare.  |Welcome to MediNova, bild 3 (även i intervjun)  | Gruppen / 2026-12-07 | Hög |  |  |
| E-002 | MediNova har patientportal och elektroniska patientjournaler. | Client briefing | Gruppen / 2026-12-07 | Hög  | 	A-004, U-003, U-004 |Var systemen finns framgår inte.  |
| E-003 | MediNova använder Microsoft 365.  | Client briefing |Gruppen / 2026-12-07  | Hög | U-009 |Vad det används till framgår inte.  |
| E-004 | MediNova har uppkopplad diagnostikutrustning. | Client briefing  |Gruppen / 2026-12-07  |Hög  | U-008 | Hur den är uppkopplad framgår inte. |
| E-005 | MediNova använder externa betaltjänster och har delvis outsourcad IT. | Client briefing | Gruppen / 2026-12-07 | Hög | A-001, A-006, U-001, U-010 |  |
| E-006 | MediNova har begränsad intern säkerhetskapacitet. | Client briefing | Gruppen / 2026-12-07 | Hög | A-001, U-006 |  |
| E-007 | Klienten uppger att tvåstegsverifiering med Microsoft används för patientinformation. | Client meeting | Gruppen 2026-07-12 | Medel | A-003, U-005 | Klientuppgift, ej verifierad. Oklart vilka system och användare det gäller. |
| E-008 | Klienten uppger att patientinformation lagras lokalt "enligt GDPR". | Client meeting | Gruppen 2026-12-07 | Medel | A-002, U-003 | Klientuppgift, ej verifierad. GDPR kräver inte i sig lokal lagring, så motiveringen behöver kontrolleras. |
| E-009 | Klienten uppger att patientuppgifter hanteras internt och betalning externt. | Client meeting | Gruppen 2026-12-07 | Medel | Klientuppgift, ej verifierad. Bokning är noterad med frågetecken. |  |
| E-010 | Klienten uppger att läkare bara har tillgång till sina egna patienters information. | Client meeting  | Gruppen 2026-12-07 | Medel | U-005 | Klientuppgift, ej verifierad. Oklart om det styrs tekniskt eller genom rutin. |
| E-011 | Klienten uppger att externa partner har tillgång genom "portalen". | Client meeting | Gruppen 2026-07-12 | Medel | A-004, U-004| Klientuppgift, ej verifierad. |
| E-012 | Anteckning om att system kan ligga nere i mer än 48 timmar. | Client meeting | Gruppen 2026-12-07 | Låg | U-002 | Noterat med frågetecken. Använd inte som fakta förrän U-002 är besvarad. |
| E-013 | Klienten nämner bokning, tidskrivning, recepthantering, journaler och betalning. | Client meeting | Gruppen 2026-12-07 | Medel | A-005, U-002, U-003 | Klientuppgift, ej verifierad. Remittering är noterad med frågetecken. |
| E-014 | Gruppens uppdrag är att förstå och bedöma säkerhetsläget, inte att ändra i systemen. | Client breefing | Gruppen 2026-12-07 | Hög | - |Besvarar gruppens fråga om vårt ansvar.  |
| E-015 | MediNova är kopplad till 1177 | Client breefing | Gruppen 2026-12-9 | Hög | E-002 | MediNova har koppling till 1177 för att patienter ska nå dem via deras system. |
| E-016 | MediNova är kopplad till försäkringskassan | Client breefing | Gruppen 2026-12-9 | Hög | E-002 | MediNova har koppling till försäkringskassan enlight "krav" (Updatera ned lag) för errsätning. |
| E-017 | MediNova har inga riktlinjer / Regelverk för AI användning | Client breefing | Gruppen 2026-12-9 | Medel | E-008 | MediNova har inga regler eller riktlinjer på tre år. |
| E-018 | MediNova är aktiva i fyra regioner. | Client breefing | Gruppen 2026-12-9 | Medel | - | MediNova är aktiva i fyra regioner; Götaland, Stockholm, ... |

## Unknowns-logg
| Unknown ID | Fråga / informationslucka | Varför svaret behövs | Prioritet | Informationsägare / källa | Deadline | Utfall / relaterad evidens |
|---|---|---|---|---|---|---|
| U-001 | Vilken åtkomst har IT-leverantören, och vem hos MediNova godkänner adminbehörigheter? | Avgör trust boundaries och vem som har störst makt i systemen. | Hög | Klienten, IT-leverantören | - | - |
| U-002 |Vilka system gäller 48 timmar, är det en gräns de klarar eller något som har hänt, och vad gör personalen under tiden?  | Avgör hur vi bedömer tillgänglighet och prioriterar tillgångar. | Hög | Klient | - | E-012, E-013 |
| U-003 |Vilka system finns lokalt respektive i molnet eller hos leverantör, och vem driftar dem?  | Vi kan inte rita systemdiagrammet utan det. | Hög |Klienten, IT-leverantören  | - | E-002, E-008, E-009, E-013 |
| U-004 | Vilken portal använder externa partner, vilka är de och vilken information kommer de åt? | Avgör externa dataflöden och trust boundaries. | Hög | Klient | - | E-002, E-011 |
| U-005 | Hur loggar patienter och personal in, och hur styrs vem som ser vilken patientinformation? | Behövs för att beskriva identitet och åtkomst i dataflödena. | Hög | Klient | - | Delvis besvarad / E-007, E-010 |
| U-006 | Vem ansvarar för säkerheten, internt och externt, och vem kontaktas om något händer? | Behövs för ansvar och beslutsvägar. | Hög | Klient | - | E-006 |
| U-007 | Vad loggas, var sparas loggarna och vem har tillgång till dem? | Avgör om en händelse kan upptäckas och utredas senare. | Medel | Klienten, IT-leverantören | - | -|
| U-008 | Hur är diagnostikutrustningen uppkopplad, och vem underhåller den? | Påverkar systemgränser och externa beroenden. | Medel | Klienten, IT-leverantören | - | E-004 |
| U-009 | Vad används Microsoft 365 till, och hanteras patientuppgifter där? | Känslig information kan finnas utanför journalsystemet. | Medel | Klient | - |E-003|
| U-010 | Hur går en betalning till, och hanterar MediNova själva kortuppgifter? | Påverkar dataflöden och om PCI DSS (Payment Card Industry Data Security Standard) kan vara aktuellt. | Låg | Klienten, betaltjänsten | - |E-005, E-009|

# Veckovis Review
- [ ] Vilka nya evidensposter har tillkommit och vilka tidigare slutsatser påverkas?
- [ ] Vilka antaganden har verifierats, avfärdats eller behöver revideras?
- [ ] Vilka unknowns blockerar analys eller beslut?
- [ ] Vilken post har högst kombination av påverkan och osäkerhet?
- [ ] Vilka risker, beslut eller åtgärder behöver uppdateras i det levande dokumentet?
- [ ] Kan en utomstående följa kedjan från källa till slutsats?
