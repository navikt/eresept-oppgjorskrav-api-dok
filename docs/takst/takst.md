# Takst

Endepunkt for takster.



| Felt                    | Verdi                                                  |
|-------------------------|--------------------------------------------------------|
| path                    | takst/takster                                          |
| query string parameter | `includeInactive`: inkluder utgåtte takster i responsen |
| method                  | GET                                                    |
| content type            | application/json                                       |

## Respons

| Felt               | Type           | Beskrivelse                                                                        |
|-------------------------------|----------------|------------------------------------------------------------------------------------|
|             | Array          | Liste med takster | 
| └─ sats            | MO| Total sats. Skal være lik egenandel + refusjonsbelop der det ikke er vaksinasjon hvor pasienten i tillegg må betale vaksinen|
| └─ egeandel            | MO| Pasientens egenandel|
| └─ refusjonsbelop            | MO| Resusjonsandel|
| └─ periode            || Gyldighetsperiode|
| └─── gydligFom| Date| Gyldig fra og med dato|
| └─── gydligTom| Date| Gyldig til og med dato, valgfri|
| └─ kreverUtlevering            | Boolean| Angir om utlevering er påkrevd|
| └─ varenr        | String| Internt varenummer i Farmalogg som identifiserer taksten for en tjeneste i apotek|
| └─ refusjonshjemler            | Array| |
| └─── | CV| Refusjonsordning (f.eks. H‑resept, LAR)|
| └─ kodeverk            | CV| Identifikasjon av sats (kodeverk, kode, visningsnavn|
| └─ vilkar            | Array| Identifikasjon av vilkår|
| └───  kodeverk| CV||
| └───  verdi| Number| Verdier på vilkår som har f.eks. fødselsår, alder|
| └───  forklaring| String| Utfyllende forklaring|


| Status | Response | Forklaring                                                             |
|--------|----------|------------------------------------------------------------------------|
| 200    | Takster  | Takster                                                                |
| 451    |          | Avtale er ikke på plass |

Eksempel på request-url:

```
/eresept/takst/takster
```
Eksempel på response:

```json
[
  {
    "sats": {
      "v": 66.25,
      "u": "NOK"
    },
    "egenandel": {
      "v": 0.0,
      "u": "NOK"
    },
    "refusjonsbelop": {
      "v": 66.25,
      "u": "NOK"
    },
    "periode": {
      "gyldigFom": "2026-01-01"
    },
    "kreverUtlevering": true,
    "varenr": "999999",
    "refusjonshjemler": [
      {
        "v": "950",
        "dn": "H-resept",
        "s": "2.16.578.1.12.4.1.1.7427"
      }
    ],
    "kodeverk": {
      "v": "AFS",
      "dn": "Arbeidspris for farmasøytisk spesialtilvirkning",
      "s": "2.16.578.1.12.4.1.1.TAKST"
    },
    "vilkar": [
      {
        "verdi": 16,
        "forklaring": "Pasient må være 16 år gammel eller eldre",
        "kodeverk": {
          "v": "ALDERMIN",
          "dn": "Alder lik eller større enn",
          "s": "2.16.578.1.12.4.1.1.xxxx"
        }
      }
    ]
  }
]
```


