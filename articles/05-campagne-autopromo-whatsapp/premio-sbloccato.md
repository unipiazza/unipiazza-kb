---
article_id: 74874
collection_id: 7182
collection: "📢 Campagne, Automazioni e Whatsapp"
title: "Premio sbloccato, il messaggio per chi ha un premio da ritirare"
slug: premio-sbloccato
description: "Avvisa i clienti appena hanno abbastanza gettoni per un premio, e ricordaglielo se non tornano a prenderlo."
status: published
written_by: 2961
keywords:
  - premio sbloccato
  - premio da ritirare
  - premio pronto
  - promemoria premio
  - ricordare i premi
  - automazioni
  - gettoni
  - messaggio automatico
is_featured: false
locale: it
updated_at: '2026-12-22'
last_synced: '2026-12-22'
---

Avere un premio pronto e non saperlo è un po' come lasciare dieci euro nella tasca della giacca invernale 🧥 Capita a tanti clienti, che raccolgono gettoni e non si accorgono di averne già abbastanza. **Premio sbloccato** li avvisa al posto tuo e, se non tornano, glielo ricorda.

La trovi nella sezione **[Automazioni](https://partner.unipiazza.it/automazioni)**, nel gruppo **Messaggi**. È disponibile con tutti i piani ed è spenta finché non la attivi tu.

## Come si imposta

**1. Apri l'Automazione**
Premi **Vedi e attiva** sulla riga **Premio sbloccato**. Se l'hai già usata, premi la matita. Prima di attivarla, la riga ti dice anche quanti dei tuoi clienti hanno già i gettoni per un premio.

![La pagina di modifica di Premio sbloccato, con il riquadro Come funziona e il bottone Salva e attiva](https://up-kb-assets.s3.eu-west-3.amazonaws.com/05-campagne-autopromo-whatsapp/74874_PremioSbloccato-Modifica.jpg)

**2. Rileggi il primo messaggio**
In **Il messaggio** trovi un testo già pronto, che puoi tenere così com'è. Con **Modifica messaggio** cambi oggetto, titolo, testo e immagine, e poi premi **Applica**. Con **Invia test** ricevi una email di prova.

**3. Decidi se mandare il promemoria**
In **Promemoria del premio** il secondo messaggio è già acceso. Parte se il cliente ha un premio pronto e non viene da un po'. In **Dopo quanti giorni senza visite** scegli l'attesa, da 7 a 90 giorni. Di partenza sono 21. Se non lo vuoi, in **Mandarlo** scegli **No**.

**4. Salva**
Premi **Salva e attiva**. Per spegnerla usa **Disattiva**.

> 💡 **Quando la attivi non parte un invio a tutti.** Il promemoria arriva a chi raggiunge i giorni di assenza da quel momento in poi. Se hai scelto 21 giorni, chi è venuto 10 giorni fa può riceverlo fra 11 giorni. Chi manca già da due mesi non lo riceve subito, ma solo se torna e poi si assenta di nuovo.

## Cosa scrivere nel testo

Il messaggio nomina da solo il premio giusto per ogni cliente, grazie a tre variabili.

🎁 **`{{PREMIO_PRONTO}}`**<br>Il premio che il cliente può ritirare. Se ne ha più di uno, è quello che vale più gettoni. Nel primo messaggio questa variabile è obbligatoria.

🔜 **`{{PROSSIMO_PREMIO}}`**<br>Il premio successivo, per chi preferisce continuare a raccogliere.

🪙 **`{{GETTONI_MANCANTI}}`**<br>I gettoni che mancano per arrivarci.

Se non c'è un premio successivo, il paragrafo con le ultime due sparisce dal messaggio. Per questo **`{{PREMIO_PRONTO}}`** va scritta in un paragrafo a parte. L'immagine di partenza è la foto del premio.

Nel primo messaggio parla solo del premio raggiunto, senza offerte o sconti. Per quelli usa una [Campagna Marketing](https://supporto.unipiazza.it/it/articles/27450-cosa-sono-le-campagne-marketing-e-come-si-creano) [[cosa-sono-le-campagne-marketing-e-come-si-creano]].

## Quando parte

✅ **Il primo messaggio**<br>Parte pochi minuti dopo che il cliente ha raggiunto i gettoni per un premio nuovo, con una visita o con un accredito fatto da te. Se succede tra le 21 e le 8, aspetta la mattina. Se il cliente ritira subito il premio, non parte. Ogni cliente lo riceve al massimo una volta ogni 14 giorni.

⏰ **Il promemoria**<br>Parte una volta sola per ogni assenza, quando sono passati i giorni che hai scelto.

I gettoni regalati all'iscrizione, da un'altra Automazione o con l'invito di un amico non fanno partire il primo messaggio. Quei clienti possono comunque ricevere il promemoria.

Per non scrivere troppo spesso alla stessa persona, nessuno dei due parte se il cliente ha ricevuto un altro messaggio automatico negli ultimi 3 giorni. Le Campagne non contano. Si fermano anche se i suoi gettoni stanno per essere azzerati.

## Chi lo riceve

**Il primo messaggio** arriva a tutti i clienti, anche a chi non ha dato il consenso alle promozioni, perché è un avviso sul loro programma fedeltà. Non arriva a chi ha disattivato gli avvisi.

**Il promemoria** arriva solo a chi ha dato il consenso alle promozioni. Trovi la differenza in [Quali consensi Privacy danno i clienti all'iscrizione?](https://supporto.unipiazza.it/it/articles/27446-quali-consensi-privacy-danno-i-clienti-all-iscrizione) [[quali-consensi-privacy-danno-i-clienti-all-iscrizione]].

Contano solo i premi che il cliente vede e può ancora ritirare, compresi quelli riservati a una lista di cui fa parte.

## Su quali canali arriva

Il tuo testo arriva via email, notifica dell'app e RCS, in base ai contatti del cliente.

Se hai collegato WhatsApp Business puoi aggiungere anche **WhatsApp**, che vale per tutti e due i messaggi. Lì arriva un testo già approvato da Meta, non quello che hai scritto tu. Sul telefono del cliente proviamo prima WhatsApp e poi RCS.

> 💶 **Su WhatsApp questi messaggi sono a pagamento, compreso il primo.** Prima di accendere il canale puoi stimare la spesa dal blocco **Il messaggio**, sotto i canali. Leggi [Come attivare WhatsApp sulle tue Automazioni](https://supporto.unipiazza.it/it/articles/61973-come-attivare-whatsapp-sulle-autopromo) [[come-attivare-whatsapp-sulle-autopromo]].

## Se hai più punti vendita

Se fai parte di una catena, in **A chi si applicano questi testi** scegli **Solo questo negozio** oppure **Tutto il brand**. Con **Tutto il brand** l'attivazione, i testi e i giorni del promemoria valgono per tutti i punti vendita, e una modifica cambia gli invii futuri di tutti.

## Cosa vedi nei risultati

👥 **Clienti raggiunti**<br>Quanti clienti hanno ricevuto almeno un messaggio.

👀 **Messaggi aperti**<br>Quanti clienti ne hanno aperto almeno uno.

🎁 **Premi ritirati**<br>Quanti clienti hanno ritirato un premio entro 7 giorni da un messaggio. Il premio ritirato nella stessa giornata in cui il cliente ha raggiunto i gettoni non conta, perché era già da te.

![I risultati di Premio sbloccato, con Clienti raggiunti, Messaggi aperti, Premi ritirati e il confronto fra i due messaggi](https://up-kb-assets.s3.eu-west-3.amazonaws.com/05-campagne-autopromo-whatsapp/74874_PremioSbloccato-Risultati.jpg)

Con il grafico sulla riga apri i risultati completi e confronti il primo messaggio con il promemoria. Per il resto leggi [Come leggere i risultati delle Automazioni](https://supporto.unipiazza.it/it/articles/70104-come-leggere-i-risultati-delle-automazioni) [[come-leggere-i-risultati-delle-automazioni]].

Un premio che aspetta è un ottimo motivo per tornare. Basta ricordarlo al momento giusto 😉
