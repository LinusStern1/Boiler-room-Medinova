# Tillgångsinventering

| ID  | Asset | Why Valuable? | Owner / stakeholder | CIA | Consequence | Unknowns |
|-----|-------|---------------|---------------------|-----|-------------|----------|
| A01 | Journalsystem | Kärnan i vården, innehåller känsliga personuppgifter | MediNova, patienter, vårdpersonal | C, I, A | **C:** Personliguppgifter PDL och GDPR **I:** Felaktig data kan ge felbehandling. **A:** Vården försvåras eller stannar. | Var lagras data? Finns backup och är den testad? |
| A02 | Bokningssystem | Patientflöde och intäkter. Visar även vilka som är patienter hos MediNova | MediNova, patienter | A, C | **A:** Inga bokningar, förlorade intäkter. **C:** Avslöjer vem som är patient. | Hur är bokning kopplad betalning? Backup? |
| A03 | Betaltjänst (extern) | MediNova får betalt | MediNova, betaltjänstleverantör, banker | I, A | **I:** Manipulerade betalningar. **A:** Uteblivna intäkter. | Vem äger tillgången? |
| A04 | Patientportal (1177) | Patienternas ingång till inloggning, provsvar och kommunikation | MediNova, patienter, Sveriges regioner | C, A | **C:** Obehörig åtkomst till andras data. **A:** Patienter når inte sina uppgifter. | Hur autentiseras patienter (BankID, lösenord)? |
| A05 | Identitetsplattform (Entra ID / M365-konton) | Nyckeln till alla system. Komprometterade konton ger bred åtkomst | MediNova, Microsoft | C, I, A | **C/I:** Kontoövertagning, privilegieeskalering. **A:** Ingen kan logga in. | Vem administrerar? Är MFA obligatoriskt för admins? |
| A06 | Diagnostikutrustning | Genererar mätdata och provsvar | MediNova | I, A | **I:** Felaktiga resultat ger felaktig diagnos. **A:** Undersökningar stoppas. | Separat nätverk? |
| A07 | Laboratorie- och provsvarsdata | Direkt underlag för medicinska beslut | MediNova, patienter | I, C | **I:** Manipulerade svar. **C:** Läckta svar. | Var lagras och hur flödar datan? |
| A08 | Microsoft 365 (e-post) | Intern och extern kommunikation, ofta med känsliga uppgifter | MediNova, Microsoft | C, A | **C:** Läckage. **A:** Kommunikationsbortfall. Phishing-ingång. | Vem konfigurerar M365? Finns mailskydd? |
