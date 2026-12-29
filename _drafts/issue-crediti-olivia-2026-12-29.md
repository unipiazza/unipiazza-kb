# Issue per Lorenzo sui crediti mensili di Olivia (aperta il 29/12/2026)

← [[KB]] · [[olivia-la-tua-consulente-fedelta-ai]]

Repo `unipiazza/unipiazza-api`, assegnata a `monossido`. Aperta il 29/12/2026, https://github.com/unipiazza/unipiazza-api/issues/451. Quando è chiusa, nell'articolo di Olivia si può togliere «di solito» dal numero dei crediti.

---

**Titolo:** Crediti mensili di Olivia legati al piano (Chiosco Plus 300, altri 100)

Oggi `package.ai.monthly_included_credits` non dipende dal piano. Il default del modello è 100 per tutti (`app/models/shop.ts`) e il valore si cambia solo a mano da Godmode. Tutti i Chiosco Plus creati da agosto sono a 100, e altri locali creati fra aprile e giugno sono rimasti a 0.

Situazione al 29/12 (`shops`, `visible: true`):

| Piano | 0 | 100 | 300 | 1.000 |
|---|---|---|---|---|
| KioskPlus | 19 | 51 | 479 | 1 |
| Kiosk | 10 | 131 | | |
| Digital | 1 | 11 | | |
| Lite | | 11 | | |

**Cosa serve**

1. Allineare i locali esistenti. I 70 KioskPlus a 0 o a 100 vanno a 300, gli 11 Kiosk e Digital a 0 vanno a 100. Il KioskPlus a 1.000 resta com'è. I crediti extra già comprati non si toccano.
2. Per i locali nuovi, 300 se il piano è KioskPlus e 100 per gli altri.
3. Quando un locale passa a KioskPlus, portare i crediti a 300. Se ne ha già di più, restano quelli.
