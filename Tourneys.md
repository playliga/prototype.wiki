# Overview

This serves a guide to outline tournament progression and how teams are invited to the latter stages of the Electronic Sports Circuit and Electronic Sports World cup tournaments.

```mermaid
flowchart TD;
    ESL_Open["Open Division"]
    ESL_Intermediate["Intermediate Division"]
    ESL_Main["Main Division"]
    ESL_Adv_1_16["Advanced Division (1st-16th)"]
    ESL_Adv_17_20["Advanced Division (17th-20th)"]
    ESL_Prem_13_20["Premier Division (13th-20th)"]
    ESL_Prem_9_12["Premier Division (9th-12th)"]
    ESL_Prem_5_8["Premier Division (5th-8th)"]
    ESL_Prem_1_4["Premier Division (1st-4th)"]

    ESC_Open["Open Qualifiers (1st-2nd)"]
    ESC_Closed["Closed Qualifiers (1st)"]
    ESC_Finals["Qualifier Finals (1st-2nd)"]
    ESC_Finals_Playoffs["Qualifier Playoffs (1st-4th)"]

    ESWC_Challengers["Major Challengers Stage (1st-2nd)"]
    ESWC_Legends["Major Legends Stage (1st-2nd)"]
    ESWC_Champions["Major Champions Stage (1st-2nd)"]
    ESWC_Playoffs["Major Playoffs"]

    ESL_Open --> ESC_Open
    ESL_Intermediate --> ESC_Open
    ESL_Main --> ESC_Open
    ESL_Adv_17_20 --> ESC_Open

    ESC_Open --> ESC_Closed
    ESL_Adv_1_16 --> ESC_Closed

    ESC_Closed --> ESC_Finals
    ESL_Prem_13_20 --> ESC_Finals

    ESC_Finals --> ESC_Finals_Playoffs

    ESC_Finals_Playoffs --> ESWC_Challengers
    ESL_Prem_9_12 --> ESWC_Challengers

    ESWC_Challengers --> ESWC_Legends
    ESL_Prem_5_8 --> ESWC_Legends

    ESWC_Legends --> ESWC_Champions
    ESL_Prem_1_4 --> ESWC_Champions
    ESWC_Champions --> ESWC_Playoffs
```
