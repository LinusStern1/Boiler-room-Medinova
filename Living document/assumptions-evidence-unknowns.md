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
| Assumption ID | Antagande | Grund / relaterad evidens | Säkerhet | Konsekvens om fel | Verifieringsmetod | Ägare / status |
|---|---|---|---|---|---|---|
|A-001|IT-leverantören har adminbehörighet i MediNovas system.|E-005, E-006|Medel|Vi ritar fel gräns mellan MediNova och leverantören.| Fråga klienten och be att få se avtal eller behörighetslista (U-001). |  |  |
| A-002 | "Lagras lokalt" betyder att journalsystemet körs på en server hos MediNova. | E-008, E-009, E-033 | Medel | Journaldata kan ligga hos en leverantör eller i molnet, och då blir dataflödena fel. | Jämfört med nätverksdiagrammet (E-033), som visar EHR i det interna nätet. Vem som driftar systemet är fortfarande öppet (U-003). | Gruppen / Verified 2026-12-27 |
|A-003  |Personalen loggar in i journalsystemet med säkerhetskort och lösenord.  | Gruppens gissning före klientsvaren. Kan krocka med E-007. |låg | Vi beskriver fel inloggning i dataflödet. |Be klienten beskriva en inloggning steg för steg (U-005).  |  |
|A-004  |Portalen som externa partner använder är samma som patientportalen.  | E-002, E-011 | låg |Vi missar ett system eller blandar ihop patienters och partners åtkomst. | Fråga vilken portal som avses (U-004). |  |
|  A-005 |Journal-, boknings- och betalsystem är de mest verksamhetskritiska tjänsterna.  | Gruppens bedömning, E-013 | Medel | Vi prioriterar fel tillgångar. | Låt klienten rangordna tjänsterna (U-002). |  |
| A-006 |Den externa betaltjänsten hanterar alla kortuppgifter.  | E-005, E-009 |låg  | Kortuppgifter kan finnas hos MediNova utan att vi räknar med det. | Be klienten beskriva en betalning steg för steg (U-010). |  |
| A-007 | Intrånget (E-020) och obehörigas åtkomst (E-019) är samma problem och gäller journalsystemet. | E-019, E-020 | Låg | Vi utreder en händelse när det kan vara två olika: intern felbehörighet och extern attack. | Be klienten beskriva varje händelse separat: när, vilket system och hur den upptäcktes (U-011, U-012). | Gruppen / Open |
| A-008 | Personal har matat in patientuppgifter i externa AI-tjänster. | E-027, E-029 | Låg | Vi över- eller underskattar risken för dataläckage och GDPR-överträdelse. | Fråga vilka tjänster och konton som används, och om möjligt anonym enkät till personalen (U-013). | Gruppen / Open |
| A-009 | Meddelandena till HR är phishing eller social engineering. | E-030 | Medel | Vi missar en pågående attack, eller felklassar ett legitimt internt flöde. | Be att få se exempel på meddelanden och fråga om någon har agerat på dem (U-014). | Gruppen / Open |
| A-010 | Identifieringen i patientportalen sker med BankID eller annan e-legitimation. | E-025 | Låg | Vi beskriver fel autentisering för patienter i dataflödet. | Fråga vilket identifieringssystem som används och för vilka användare (U-015). | Gruppen / Open |
| A-011 | Boknings- och betalsystemet delar data, så betalningsuppgifter kopplas till patientens identitet. | E-026 | Låg | Vi missar ett dataflöde med känsliga uppgifter mellan två system. | Be klienten visa flödet från bokning till betalning (U-010). | Gruppen / Open |
| A-012 | Cookies är kryperade med TLS eller HTMLS | E-031, Dataskydslagen | Medel | Företagets login och sessioner är öppet för alla koplade till nätverket. | - |  |

## Evidens logg
| Evidens ID | Observation | Källa / plats  | Insamlad av / datum | Tillförlitlighet | Relaterade ID  | Kommentar |
|---|---|---|---|---|---|---|
| E-001 | MediNova är en svensk specialistvårdgivare med cirka 60 medarbetare.  |Welcome to MediNova, bild 3 (även i intervjun)  | Gruppen / 2026-12-07 | Hög |  |  |
| E-002 | MediNova har patientportal och elektroniska patientjournaler. | Client briefing | Gruppen / 2026-12-07 | Hög  | 	A-004, U-003, U-004 |Var systemen finns framgår inte.  |
| E-003 | MediNova använder Microsoft 365.  | Client briefing |Gruppen / 2026-12-07  | Hög | U-009 |Vad det används till framgår inte.  |
| E-004 | MediNova har uppkopplad diagnostikutrustning. | Client briefing  |Gruppen / 2026-12-07  |Hög  | U-008 | Hur den är uppkopplad framgår inte. |
| E-005 | MediNova använder externa betaltjänster och har delvis outsourcad IT. | Client briefing | Gruppen / 2026-12-07 | Hög | A-001, A-006, U-001, U-010 |  |
| E-006 | MediNova har begränsad intern säkerhetskapacitet. | Client briefing | Gruppen / 2026-12-07 | Hög | A-001, U-006 |  |
| E-007 | Klienten uppger att tvåstegsverifiering med Microsoft används för patientinformation. | Client meeting | Gruppen 2026-12-07 | Medel | A-003, U-005 | Klientuppgift, ej verifierad. Oklart vilka system och användare det gäller. |
| E-008 | Klienten uppger att patientinformation lagras lokalt "enligt GDPR". | Client meeting | Gruppen 2026-12-07 | Medel | A-002, U-003 | Klientuppgift, ej verifierad. GDPR kräver inte i sig lokal lagring, så motiveringen behöver kontrolleras. |
| E-009 | Klienten uppger att patientuppgifter hanteras internt och betalning externt. | Client meeting | Gruppen 2026-12-07 | Medel | Klientuppgift, ej verifierad. Bokning är noterad med frågetecken. |  |
| E-010 | Klienten uppger att läkare bara har tillgång till sina egna patienters information. | Client meeting  | Gruppen 2026-12-07 | Medel | U-005 | Klientuppgift, ej verifierad. Oklart om det styrs tekniskt eller genom rutin. |
| E-011 | Klienten uppger att externa partner har tillgång genom "portalen". | Client meeting | Gruppen 2026-12-07 | Medel | A-004, U-004| Klientuppgift, ej verifierad. |
| E-012 | Anteckning om att system kan ligga nere i mer än 48 timmar. | Client meeting | Gruppen 2026-12-07 | Låg | U-002 | Noterat med frågetecken. Använd inte som fakta förrän U-002 är besvarad. |
| E-013 | Klienten nämner bokning, tidskrivning, recepthantering, journaler och betalning. | Client meeting | Gruppen 2026-12-07 | Medel | A-005, U-002, U-003, E-024 | Klientuppgift, ej verifierad. Remittering är noterad med frågetecken. |
| E-014 | Gruppens uppdrag är att förstå och bedöma säkerhetsläget, inte att ändra i systemen. | Client breefing | Gruppen 2026-12-07 | Hög | - |Besvarar gruppens fråga om vårt ansvar.  |
| E-015 | MediNova är kopplad till 1177 | Client breefing | Gruppen 2026-12-9 | Hög | E-002 | MediNova har koppling till 1177 för att patienter ska nå dem via deras system. |
| E-016 | MediNova är kopplad till försäkringskassan | Client breefing | Gruppen 2026-12-9 | Hög | E-002 | MediNova har koppling till försäkringskassan enlight "krav" (Updatera ned lag) för errsätning. |
| E-017 | MediNova har inga riktlinjer / Regelverk för AI användning | Client breefing | Gruppen 2026-12-9 | Medel | E-008 | MediNova har inga regler eller riktlinjer på tre år. |
| E-018 | MediNova är aktiva i fyra regioner. | Client breefing | Gruppen 2026-12-9 | Medel | - | MediNova är aktiva i fyra regioner; Götaland, Stockholm, ... |
| E-019 | Klienten uppger att obehöriga ibland verkar se patientuppgifter. | Client meeting | Gruppen / 2026-12-09 | Medel | A-007, U-012 | Klientuppgift, ej verifierad. "Verkar" – oklart vilka som ser vad och hur det upptäckts. |
| E-020 | Klienten har fått kännedom om intrång i patientjournal. | Client meeting | Gruppen / 2026-12-09 | Medel | A-007, U-011 | Klientuppgift, ej verifierad. Kan vara en personuppgiftsincident med anmälningsplikt till IMY. Oklart om den är anmäld. |
| E-021 | MediNova är under tillväxt. | Client meeting | Gruppen / 2026-12-09 | Medel | U-017 | Fler användare, system och regioner ökar attackytan. |
| E-022 | IT-leverantören säger att säkerheten är god, men ledningen vill veta om den räcker. | Client meeting | Gruppen / 2026-12-09 | Medel | A-001, U-016 | Leverantörens påstående är inte underbyggt. Det motiverar uppdraget (se E-014). |
| E-023 | En representant från IT-leverantören är tillgänglig för gruppen. | Client meeting | Gruppen / 2026-12-09 | Hög | U-001, U-003, U-006, U-007 | Möjlig källa för tekniska frågor. |
| E-024 | MediNova erbjuder diagnostik. Personalen remitterar och ställer diagnoser. | Client meeting | Gruppen / 2026-12-09 | Medel | E-013, U-008 | Bekräftar remittering, som var noterad med frågetecken i E-013. |
| E-025 | Bokning och hantering av vård sker via patientportalen, som har ett identifieringssystem. | Client meeting | Gruppen / 2026-12-09 | Medel | A-010, U-005, U-015 | Vilket identifieringssystem framgår inte. |
| E-026 | Betalsystemet är kopplat till tidsbokningen. | Client meeting | Gruppen / 2026-12-09 | Medel | A-006, A-011, U-010 | Hur kopplingen ser ut tekniskt framgår inte. |
| E-027 | Personal använder AI-chattbottar på eget initiativ och på arbetstid. | Client meeting | Gruppen / 2026-12-09 | Medel | E-017, A-008, U-013 | Klientuppgift. Pågått sedan AI blev populärt för cirka 3 år sedan. |
| E-028 | En IT-chef varnade på ett personalmöte för att gratisversioner av AI-tjänster kan ge leverantören rättigheter till den data man matar in. | Client meeting | Gruppen / 2026-12-09 | Låg | E-027, U-013 | Andrahandsuppgift, "för ett tag sedan". Påståendet behöver kontrolleras mot respektive tjänsts villkor. |
| E-029 | Ledningen oroar sig för att personal har matat in patientdata i AI-modeller. | Client meeting | Gruppen / 2026-12-09 | Medel | A-008, U-013 | Oro, inte bekräftat. Om det stämmer kan det vara en personuppgiftsincident. |
| E-030 | HR får meddelanden från okänd avsändare med uppmaning att skriva och vidarebefordra meddelanden till chefer. | Client meeting | Gruppen / 2026-12-09 | Medel | A-009, U-014 | Mönstret liknar social engineering, t.ex. VD-bedrägeri. |
| E-031 | login använder sig av cookies / Autherisation tokens | Svar från IT-ansvarig | 2026-12-16 | Hög | - |  |
| E-032 | Login sessioner är öppna i 30 minuter | Svar från IT-ansvarig | 2026-12-16 | Hög | - |  |
| E-033 | Nätverksdiagrammet visar EHR, patient data repository och identity provider (AD/Entra ID) i det interna nätet, och portal och WAF i DMZ. | Diagrams/Network_diagram.png | Simon / 2026-12-27 | Medel | A-002, U-003 | Ange vem som tagit fram diagrammet. |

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
| U-011 | Vad hände vid intrånget i patientjournalen: när, i vilket system, hur upptäcktes det och är det anmält till IMY? | Avgör allvar, anmälningsplikt (GDPR art. 33, 72 timmar) och vilka åtgärder som behövs. | Hög | Klienten, IT-leverantören | - | E-020 |
| U-012 | Vilka obehöriga har sett patientuppgifter, i vilka situationer, och följs åtkomstloggar upp? | Avgör om behörighetsstyrningen fungerar (jämför E-010) och om loggkontroll sker. | Hög | Klienten, IT-leverantören | - | E-019, E-010, U-007 |
| U-013 | Vilka AI-tjänster används, med privata eller företagets konton, och har patientdata matats in? | Avgör risk för dataläckage och behov av AI-riktlinjer. | Hög | Klient, personal | - | E-017, E-027, E-028, E-029 |
| U-014 | Vad innehåller meddelandena till HR, varifrån kommer de, och har någon agerat på dem? | Avgör om det pågår ett social engineering-angrepp. | Hög | Klient, HR | - | E-030 |
| U-015 | Vilket identifieringssystem används i patientportalen, och gäller det även personal och partner? | Behövs för identitet och åtkomst i dataflödena. | Medel | Klienten, IT-leverantören | - | E-025, U-005 |
| U-016 | Vad grundar IT-leverantören sitt påstående om att det är säkert på (avtal, certifieringar, revisioner)? | Avgör hur mycket vi kan lita på leverantörens bedömning. | Medel | IT-leverantören | - | E-022 |
| U-017 | Hur påverkar tillväxten IT-miljön: nya regioner, system, personal eller leverantörer? | Påverkar attackyta och prioritering framåt. | Låg | Klient | - | E-018, E-021 |
| U-018 | Vilka data skickas till och från 1177 och Försäkringskassan, och hur är kopplingarna skyddade? | Externa dataflöden med känsliga uppgifter och trust boundaries. | Medel | Klienten, IT-leverantören | - | E-015, E-016 |
| U-019 | Loggas inloggningar och sessioner i patientportalen/IdP (användar-ID, tid, källa, lyckad/misslyckad), hur länge sparas de och kan de ändras eller raderas? | Avgör om en inloggning kan styrkas i efterhand (T-03) och om incidenter som E-019/E-020 kan utredas. | Hög | Klienten, IT-leverantören (E-023) | - | U-007, E-031, E-032 |
| U-020 | Har portalen skydd mot överbelastning, rate-limiting och tidgränsare | Risk för systemet blir otillgänglig vid DDoS attack | Hög | Klient | - | E-002, E-012, E-025 |
| U-021 | Övervakas överbelastning och vem larmas? | Viktig att veta när incident händer och kan motverka det för att behålla Availibity | Medel | Klient | - | |
| U-022 | Vilka roller och leverantörer kan ändra labbresultat i journalsystemet? | Avgör sannolikheten för T-04. | Hög | Klienten, IT-leverantören | - | U-001 |
| U-023 | Kommer labbresultat från egna instrument, ett externt labb eller båda? | Avgör var en ändring kan ske. | Medel | Klienten | - | E-004 |

# Veckovis Review
- [ ] Vilka nya evidensposter har tillkommit och vilka tidigare slutsatser påverkas?
- [ ] Vilka antaganden har verifierats, avfärdats eller behöver revideras?
- [ ] Vilka unknowns blockerar analys eller beslut?
- [ ] Vilken post har högst kombination av påverkan och osäkerhet?
- [ ] Vilka risker, beslut eller åtgärder behöver uppdateras i det levande dokumentet?
- [ ] Kan en utomstående följa kedjan från källa till slutsats?
