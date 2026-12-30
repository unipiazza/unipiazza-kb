# 📖 KB — Knowledge Base

← [[Unipiazza]]

Knowledge Base Customerly gestita **in locale e in markdown**, con sync locale → Customerly:
141 articoli in 20 collezioni. È la documentazione utente del prodotto, e alimenta anche
Olivia AI.

> ⚠️ Leggi sempre `overview.md` [[overview]] a inizio sessione: contiene la mappa completa di
> collezioni e articoli (article_id, slug, status). Senza, lavori alla cieca.

I `.md` in `articles/` sono la **fonte di verità**. Il frontmatter lega il file all'`article_id`
Customerly e conserva i campi obbligatori per l'upsert: non rimuoverlo. È un **repo git**.

Specifica completa in `BRIEF.md` [[BRIEF]] · audit dei problemi aperti in `AUDIT-KB.md`.

> Le istruzioni operative per Claude stanno nel `CLAUDE.md` di questa cartella.

- Prompt completo per far aggiornare la KB a un altro LLM (locale, Customerly, GitHub, S3, Slack): [[ISTRUZIONI-AGGIORNAMENTO-KB]]

- Confronto con il sito V3: [[CONFRONTO-SITO-V3]]
- Review delle funzionalità del gestionale non coperte dalla KB (20/11/2026): [[review-funzionalita-gestionale-2026-11-20]]
  - Bozze del 21/11/2026, da approvare: [[lotto-1-correzioni-2026-11-21]], gruppi [[A-dispositivi-azioni-giftcard-wallet]], [[B-whatsapp]], [[C-campagne-marketing]], [[D-booster-abbonamenti-premi]], [[E-clienti]], [[F-vetrina-chiosco-dominio]], [[G-olivia-permessi-notifiche]]
  - Domande e bug per Lorenzo: [[domande-lorenzo-2026-11-21]]
- Proposta orari del team (lun-ven 9-18) e Olivia fuori orario (23/11/2026): [[proposta-orari-assistenza-2026-11-23]]
  - Aura su Customerly, cosa dire quando scala fuori orario: [[proposta-aura-fuori-orario-2026-11-23]]
    - Risposta nel thread di #news per Tommaso e Roberta: [[messaggio-thread-aura-fuori-orario-2026-11-23]]
- Messaggio per #news su Recensioni, Pagine e Premio sbloccato (22/12/2026), bozza: [[messaggio-news-2026-12-22]]
- Messaggio per #news su sezione Chiosco e ultimi rilasci (29/12/2026), inviato: [[messaggio-news-2026-12-29]]
- Issue per Lorenzo sui crediti mensili di Olivia (29/12/2026), aperta: [[issue-crediti-olivia-2026-12-29]]
- Pausa dell'abbonamento per gli stagionali (30/12/2026), bozza da approvare: [[come-mettere-in-pausa-l-abbonamento-se-chiudi-per-stagione]]
- Extra e Shop, articolo pronto da pubblicare quando si aprono le schede: [[extra-shop-strumenti-e-offerte-partner]] e [[aggiunte-quando-aprono-le-schede]]
