```mermaid
flowchart TD
    CEO["CEO / Lednings-team"]
    HR["HR / Managment-team"]
    IT["IT team"]
    EXT["Extern betalning / delvis outsourcad"]
    LAK["Läkare"]
    BMA["BMA<br>Biomedisinska-analytiker"]
    SSK["Sjuksköterska"]
    REC["Reception"]
    PAT["Patient / kund"]

    CEO --- HR
    CEO --- IT
    HR --- LAK
    HR --- REC
    IT --- EXT
    LAK --- BMA
    LAK --- SSK
    BMA --- SSK
    SSK --- PAT
    REC --- PAT
```