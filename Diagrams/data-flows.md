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