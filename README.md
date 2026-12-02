# welia-embed-test

Pagina di test interna per il booking WELIA in iframe su un dominio diverso da `booking.dogeholding.it`.

`github.io` è nella Public Suffix List, quindi per il browser questa pagina è un sito diverso dal booking. È lo scenario delle landing dei clienti.

- A: tenant `welia-lab` (Easy!Appointments 1.6.1)
- B: tenant `nf-prova` (Easy!Appointments 1.6.0), controllo

Parametri opzionali dell'URL:

| Parametro | Uso | Default |
|---|---|---|
| `a`, `b` | slug dei tenant | `welia-lab`, `nf-prova` |
| `aq`, `bq` | query string del booking (es. `service=1&provider=2&language=english`) | vuota; `service=1&provider=2` |

Nessun segreto e nessun dato personale nel repository.
