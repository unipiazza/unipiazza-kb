---
article_id: 71701
collection_id: 8104
collection: 🧩 Integrazioni
title: Collega Unipiazza a Claude, ChatGPT e agli altri assistenti AI
slug: collega-unipiazza-a-claude-chatgpt-e-altri-assistenti-ai
description: Fai domande sul tuo programma fedeltà direttamente dal tuo assistente AI preferito. Il collegamento legge i dati e non modifica nulla.
status: published
written_by: 2961
keywords:
  - MCP
  - mcp.unipiazza.it
  - Claude
  - ChatGPT
  - Codex
  - connettore
  - assistente AI
  - intelligenza artificiale
  - collegamenti AI
  - revocare collegamento
is_featured: false
locale: it
updated_at: '2026-12-29'
last_synced: '2026-12-29'
---

Usi già Claude o ChatGPT per lavoro? Adesso puoi chiedergli anche come va il tuo programma fedeltà. Colleghi il tuo profilo Unipiazza una volta sola e l'assistente legge i dati dei tuoi locali, senza copiare numeri a mano. 🤖

Il collegamento usa il Model Context Protocol (MCP), lo standard con cui gli assistenti AI si collegano ai servizi esterni. L'indirizzo da usare è sempre **https://mcp.unipiazza.it/mcp**.

## Cosa può fare l'assistente

L'assistente usa gli stessi dati di Olivia, la tua Consulente Fedeltà AI nel Gestionale. Può leggere:

📊 statistiche e andamento per periodo, visite per giorno e fascia oraria
👥 clienti, liste clienti, storico movimenti e compleanni
📣 campagne, destinatari e risultati delle automazioni
🎁 premi riscattati, Booster, abbonamenti, Wallet e gift card
⭐ recensioni Google, voto medio e risposte
📄 Pagine, con partecipanti e prenotazioni
📚 la guida Unipiazza e il calendario marketing, per idee e procedure

Ecco qualche domanda da cui partire.

💬 "Com'è andata questa settimana?"
💬 "Quanti clienti attivi ho?"
💬 "Come riattivo i clienti inattivi?"
💬 "Confronta le visite di novembre con quelle di ottobre"

Il collegamento è **in sola lettura** e non cambia niente nel tuo locale. Per creare campagne, Booster, abbonamenti o modificare la Vetrina usa il [Gestionale](https://partner.unipiazza.it), dove Olivia può prepararti le proposte già pronte.

Il collegamento è incluso in tutti i pacchetti Unipiazza e non usa i crediti AI di Olivia. 🎉

## Come si collega

Scegli il tuo assistente e incolla l'indirizzo `https://mcp.unipiazza.it/mcp`.

**Claude** (web, app desktop e smartphone)<br>Vai in **Impostazioni › Connettori**, premi **Aggiungi connettore personalizzato** e incolla l'indirizzo.

**ChatGPT** (web, piani Pro, Business, Enterprise ed Edu)<br>Vai in **Plugins**, premi **+** e scegli **Add custom MCP server**. Incolla l'indirizzo, scegli **OAuth**, poi premi **Create as a plugin** e installalo. In chat lo richiami scrivendo **@**. Nei piani Business ed Enterprise il plugin lo crea chi gestisce lo spazio di lavoro ChatGPT della tua azienda.

**Codex** (app ChatGPT per computer, anche con il piano Plus)<br>Vai in **Plugin › MCP › Aggiungi**, scegli il tipo **HTTP**, incolla l'indirizzo e lascia vuoto il campo del token.

**Altri assistenti** (Claude Code, Cursor, VS Code e simili)<br>Aggiungi un server MCP remoto con lo stesso indirizzo. L'accesso avviene con OAuth, come per gli altri.

## Autorizza l'accesso

La prima volta l'assistente apre una pagina di Unipiazza nel browser.

1️⃣ Entra con la stessa email o lo stesso numero che usi nel Gestionale.<br>2️⃣ Compare la pagina **Autorizza accesso MCP**. Controlla con quale profilo sei entrato, quale app chiede l'accesso e l'indirizzo a cui andranno i dati.<br>3️⃣ Se torna tutto, premi **Autorizza**. Il browser ti riporta all'assistente e il collegamento è pronto. 🚀

<table style="min-width:25px;"><colgroup><col style="min-width:25px;"></colgroup><tbody><tr><td colspan="1" rowspan="1"><p><strong>🔒 Importante: </strong>premi Autorizza solo se hai avviato tu il collegamento dal tuo assistente. Se ricevi un link di autorizzazione da qualcun altro, anche via email o WhatsApp, non aprirlo e scrivici.</p></td></tr></tbody></table>

Se la pagina dice **Il link è scaduto o non è valido** oppure **Questo link è già stato usato**, torna sull'assistente e avvia di nuovo il collegamento. Il link vale 10 minuti e si usa una volta sola.

## Se hai più locali

L'assistente vede tutti i locali del tuo profilo e ti chiede su quale lavorare. Più locali insieme si possono analizzare solo se condividono lo stesso programma fedeltà, come succede nelle catene.

## Controlla e revoca i collegamenti

Nel Gestionale premi sul tuo nome in alto a destra e scegli **Integrazione API**. Sotto le chiavi API trovi **Collegamenti AI (MCP)**, con un elenco di tutti gli assistenti collegati al tuo profilo. Per ognuno vedi:

🤖 **Assistente**, il nome con cui si è presentata l'app
📅 **Collegato il** e **Ultimo utilizzo**
⏳ **Scade il**, la data in cui il collegamento scade se non lo usi

Un collegamento scade da solo dopo **90 giorni senza utilizzo**, e ogni volta che lo usi la scadenza si sposta avanti. Per togliere subito l'accesso premi l'icona del cestino e conferma con **Revoca**.

Dopo una revoca o una scadenza l'assistente ti avvisa con **Accesso a Unipiazza revocato o scaduto**. Scollega il connettore, ricollegalo e autorizza di nuovo.

## Dove vanno i dati

I risultati delle domande arrivano all'assistente che hai collegato, e li tratta secondo le condizioni del servizio AI che usi. Unipiazza non conserva quello che l'assistente legge. Teniamo traccia solo di quale informazione è stata chiesta, quando e da quale profilo.

L'elenco aggiornato di tutto quello che l'assistente può leggere è su [mcp.unipiazza.it](https://mcp.unipiazza.it).

Hai un dubbio o qualcosa non funziona? Scrivici dalla chat del Gestionale e ti aiutiamo. ✌️
