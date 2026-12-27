# MediNova – systemkontext för hotmodellen
Undervisningsmodell. Flödena bygger på kursens Data flows.pdf och är inte bekräftade.
DF-1 = patientinloggning (F1.x), DF-2 = visa labbsvar (F2.x). Varje ram är en preliminär trust boundary.

```mermaid
flowchart LR
  subgraph EXT["Users (external) och internet"]
    E1["E1 Patient (A01)"]
    IT["IT-leverantör (A02)"]
  end
  subgraph DMZ["DMZ, public-facing"]
    E2["E2 Patientportal (A04)"]
    WAF["Reverse proxy / WAF (A05)"]
  end
  subgraph MGMT["Management network"]
    ADM["Admin systems (A11)"]
  end
  subgraph INT["Internal network"]
    E3["E3 Identity provider, AD/Entra ID (A06)"]
    E5["E5 EHR (A08)"]
    E6[("E6 Patient data repository (A09)")]
    SIEM["Logging och SIEM (A15)"]
  end

  E1 -->|F1.1 credentials| E2
  E2 -->|F1.2 autentiseringsförfrågan| WAF
  WAF --> E3
  E3 -->|F1.5 token| WAF
  WAF --> E2
  E2 -->|F1.6 bekräftelse| E1

  E1 -->|F2.1 begär labbsvar| E2
  E2 -->|F2.2 förfrågan| WAF
  WAF --> E5
  E5 -->|F2.3 hämta| E6
  E6 -->|F2.4 data| E5
  E5 -->|F2.5 svar om behörig| WAF
  WAF --> E2
  E2 -->|F2.6 visa| E1

  IT --> ADM
  ADM -->|management| E5
  E5 -.-> SIEM
```