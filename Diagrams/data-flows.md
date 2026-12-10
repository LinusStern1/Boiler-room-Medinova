# Data-Flows Basic

## Läshänvisning.

- `...` = Dotted line is encrypted.
- `-->` = Arrows are one way.
- `---` = Two-ways-handshake.

```mermaid
flowchart TD
    Patient["Patient"]
    Portal1177["1177-portalen"]
    Patientportal["Patientportal<br/>- Bokning<br/>- Identifiering"]
    Betalning["Betalning System"]
    EPJ["Elektroniska Patientjournaler"]
    MFA["MFA / Extra-ID"]
    OutsourcadIT["Delvis /<br/>Outsourcad IT"]
    Vardpersonal["Vårdpersonal<br/>- remisser<br/>- Diagnoser<br/>- Diagnostik"]
    Diagnostikutrustning["Diagnostik-utrustning"]
    Labb["Labb"]
    M365["Microsoft 365 kommunikation"]

    Patient --- Portal1177
    Portal1177 --- Patientportal
    Patientportal --- Betalning
    Patientportal --- EPJ
    Betalning --- Vardpersonal
    EPJ --- Vardpersonal
    EPJ -.- Portal1177
    OutsourcadIT --> Betalning
    Vardpersonal --> MFA
    MFA --> EPJ
    Vardpersonal --- M365
    Vardpersonal --- Diagnostikutrustning
    Diagnostikutrustning --- Labb

    classDef green fill:#60a917,stroke:#2D7600,color:#ffffff
    class Patientportal,EPJ,MFA,OutsourcadIT green
```