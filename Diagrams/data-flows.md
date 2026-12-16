# Data-Flows Basic

## Läshänvisning.

- `...` = Dotted line is encrypted.
- `-->` = Arrows are one way.
- `---` = Two-ways-handshake.

```mermaid
flowchart TD
    Patient["Patient"]
    BankID["Bank-ID / Identifiering"]
    Portal1177["1177-portalen"]
    Patientportal["Patientportal<br/>- Bokning<br/>- Identifiering"]
    Betalning["Betalning System"]
    EPJ["Elektroniska Patientjournaler"]
    MFA["MFA / Extra-ID"]
    OutsourcadIT["Delvis /<br/>Outsourcad IT"]
    LokalaServrar["Lokala Servrar<br/>'Patientdatalagen'"]
    Vardpersonal["Vårdpersonal<br/>- remisser<br/>- Diagnoser<br/>- Diagnostik"]
    Diagnostikutrustning["Diagnostik-utrustning"]
    Labb["Labb"]
    M365["Microsoft 365 kommunikation"]

    Patient -->|inloggning| BankID
    BankID -.-|identitet| Portal1177
    Portal1177 ---|bokning, ärenden| Patientportal
    Patientportal -.-|betalning| Betalning
    Patientportal -.-|bokningsdata| EPJ
    Patientportal -->|lagring| LokalaServrar
    EPJ -.-|journalinsyn| Portal1177
    EPJ -.-|lagring| LokalaServrar
    EPJ ---|krypterad-syn| Vardpersonal
    Betalning -.- Vardpersonal
    OutsourcadIT --> Betalning
    Vardpersonal -->|autentisering| MFA
    MFA -.-> EPJ
    Vardpersonal --- M365
    Vardpersonal --- Diagnostikutrustning
    Diagnostikutrustning --- Labb
    Labb --> MFA

    classDef green fill:#60a917,stroke:#2D7600,color:#ffffff
    classDef blue fill:#1ba1e2,stroke:#006EAF,color:#ffffff
    class Patientportal,EPJ,MFA,OutsourcadIT green
    class LokalaServrar blue
```

# Data-Flows Basic

## Läshänvisning

**Färg på lådor** (följer Säkerhetsgrad i Reading Guide)

| Färg | Betydelse |
|---|---|
| 🟩 Grön | Bekräftad – stöds av E med hög säkerhet |
| 🟨 Gul | Klientuppgift – E med medelhög säkerhet, ej verifierad |
| 🟧 Orange | Antagande – bygger på A med låg säkerhet |
| ⬜ Grå streckad | Okänt – ingen evidens |

**Linjer**

- `-->` heldragen = kopplingen har stöd i en E-post.
- `-.->` streckad = kopplingen är ett antagande, okänd eller saknar evidens.
- `-->` = enkelriktat flöde, `<-->` = tvåvägsflöde.
- Varje låda och linje anger de A/E/U-ID som den bygger på.

```mermaid
%%{init: {"themeCSS": ".edgeLabel, .edgeLabel p, .edgeLabel span, .labelBkg { background: transparent !important; background-color: transparent !important; } .edgeLabel rect { opacity: 0 !important; }"}}%%
flowchart TD
    Patient["Patient<br/>E-002 · E-025"]
    BankID["Bank-ID / Identifiering<br/>(BankID? – antagande)<br/>E-025 · A-010 · U-015"]
    Portal1177["1177-portalen<br/>E-015 · U-018"]
    Patientportal["Patientportal<br/>- Bokning<br/>- Identifiering<br/>E-002 · E-013 · E-025<br/>A-004 · A-005"]
    Betalning["Betalning System<br/>E-005 · E-009 · E-026<br/>A-006 · A-011 · U-010"]
    EPJ["Elektroniska Patientjournaler<br/>E-002 · E-009 · E-013 · A-005 · U-003<br/>intrång: E-019 · E-020 · A-007"]
    MFA["MFA / Extra-ID (Microsoft)<br/>E-007 · A-003 · U-005"]
    OutsourcadIT["Delvis /<br/>Outsourcad IT<br/>E-005 · E-022 · E-023<br/>A-001 · U-001 · U-016"]
    LokalaServrar["Lokala Servrar<br/>('lagras lokalt enligt GDPR')<br/>E-008 · A-002 · U-003"]
    Vardpersonal["Vårdpersonal<br/>- Remisser<br/>- Diagnoser<br/>- Diagnostik<br/>E-001 · E-010 · E-024"]
    Diagnostikutrustning["Diagnostik-utrustning<br/>E-004 · U-008"]
    Labb["Labb<br/>(antagande)"]
    M365["Microsoft 365 kommunikation<br/>E-003 · U-009"]

    Patient -->|"inloggning · E-025"| BankID
    BankID <-.->|"identitet · A-010"| Portal1177
    Portal1177 <-.->|"bokning, ärenden? · U-018"| Patientportal
    Patientportal <-->|"betalning · E-026"| Betalning
    Patientportal <-.->|"bokningsdata · U-003"| EPJ
    Patientportal -.->|"lagring · A-002"| LokalaServrar
    EPJ <-.->|"journalinsyn? · U-018"| Portal1177
    EPJ <-.->|"lagring · A-002"| LokalaServrar
    EPJ <-->|"egna patienter · E-010"| Vardpersonal
    Betalning <-.->|"antagande"| Vardpersonal
    OutsourcadIT -.->|"antagande"| Betalning
    OutsourcadIT -.->|"adminbehörighet? · A-001 · U-001"| EPJ
    Vardpersonal -->|"autentisering · E-007"| MFA
    MFA -->|"åtkomst · E-007 · A-003"| EPJ
    Vardpersonal <-->|"E-003 · U-009"| M365
    Vardpersonal <-->|"remiss / diagnos · E-024"| Diagnostikutrustning
    Diagnostikutrustning <-.->|"U-008"| Labb
    Labb -.->|"antagande"| MFA

    classDef verified fill:#60a917,stroke:#2D7600,color:#ffffff
    classDef medel fill:#e3c800,stroke:#B09500,color:#000000
    classDef antagande fill:#fa6800,stroke:#C73500,color:#ffffff
    classDef okand fill:#f5f5f5,stroke:#666666,color:#333333,stroke-dasharray:5 5
    classDef note fill:none,stroke:none,color:#333333

    class Patient,Portal1177,Patientportal,Betalning,EPJ,OutsourcadIT,Vardpersonal,Diagnostikutrustning,M365,L1 verified
    class MFA,L2 medel
    class BankID,LokalaServrar,L3 antagande
    class Labb,L4 okand
    class L5 note
```
