# Role & Responsibility Matrix

## 1. Fyra perspektiv på säkerhet

| Roll | Huvudfråga | Äger / ansvarar för | Typiskt underlag | Källa |
|---|---|---|---|---|
| **SOC-analytiker** | Vad händer just nu? | Övervakning, triage och teknisk utredning av händelser | Loggar, larm, tidslinjer, tekniska spår | Bild 9 |
| **Informationssäkerhetsansvarig (ISO)** | Är vi tillräckligt säkra? | Styrning av risker och kontroller (ISMS), rapportering till ledningen, samordning vid incident | Riskregister, mätetal, revisionsresultat, incidentrapporter | Bild 9, Jobb 1 |
| **GRC-/processpecialist** | Gör vi rätt saker på ett verifierbart och repeterbart sätt? | Gör om krav till rutiner, håller dokumentation och evidens i ordning, följer upp åtgärder | Rutiner, policyer, avtal, åtgärdslistor, bevis för efterlevnad | Bild 9, Jobb 2 |
| **Cybersäkerhetsrådgivare** | Vad bör klienten göra, och hur ska det förklaras? | Rekommendationer, riskkommunikation anpassad till mottagaren | Samlad bild från övriga roller, verksamhetens mål | Bild 9, Jobb 3 |

## 2. Situationsmatris

| Situation | Lead | Support | Underlag som behövs | Decision owner | Motivering |
|---|---|---|---|---|---|
| **Misstänkt inloggning** | SOC-analytiker | ISO (samordning, eskalering), IT-leverantören (åtkomst till system och loggar) | Inloggningsloggar (tid, konto, källa/IP, enhet), MFA-händelser, vad kontot har rört efter inloggningen, användarens egen förklaring | MediNova: den som har mandat att klassa händelsen som incident och beslutar om åtgärder som att spärra kontot. Vem det är är okänt (U-006) | Det är först en teknisk fråga: vad hände egentligen? SOC tar fram fakta, men att spärra ett konto i vården kan stoppa arbetet och kräver beslut av någon med mandat.|
| **Tillsynsmyndighet frågar om åtkomstrisk** | ISO | GRC (samlar evidens och dokumentation), rådgivare (formulerar svaret), SOC (tar fram åtkomstloggar) | Behörighetslistor, senaste genomgång av behörigheter, policy för åtkomst till journaler, loggning av journalåtkomst, avtal om leverantörens åtkomst | MediNovas ledning, som är ytterst ansvarig mot myndigheten | ISO äger risk- och kontrollbilden och kontakten med myndigheter (Jobb 1). Svaret måste bygga på evidens, inte på påståenden, och det är GRC:s styrka (Jobb 2). Vilken myndighet och vilka krav som gäller är okänt. |
| **Leverantören kan inte visa återställningstester** | GRC-/processpecialist | ISO (bedömer risken), rådgivare (rekommenderar åtgärd), IT-leverantören | Avtal och SLA, krav på backup och återställning, testrapporter, backupjournaler, hur länge verksamheten klarar ett avbrott | MediNovas ledning eller avtalsägare: kräva test, acceptera risken eller eskalera | Det handlar om att följa upp ett leverantörsåtagande med bevis. "Backup finns" är inte samma sak som "backupen går att återställa". Beslutet påverkar avtal och budget och ligger därför hos ledningen. |