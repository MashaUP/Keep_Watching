# Guida a Keep Watching

Tutto quello che non serve al primo avvio. Per installare e iniziare basta il [README](../README.md).

- [Il menu, sezione per sezione](#il-menu-sezione-per-sezione)
- [Opzioni e valori di serie](#opzioni-e-valori-di-serie)
- [I pulsanti sul player](#i-pulsanti-sul-player)
- [Scorciatoie](#scorciatoie)
- [Permessi](#permessi)
- [Aggiornare](#aggiornare)
- [Problemi comuni](#problemi-comuni)
- [Limiti noti](#limiti-noti)

## Il menu, sezione per sezione

| Sezione del menu | Cosa contiene |
|---|---|
| **Panoramica** | Interruttore generale, stato della scheda, profilo, timer, episodi di fila, avviso di aggiornamento |
| **Riproduzione** | Cambio episodio, conto alla rovescia, limite di episodi, intro e titoli, serie salvate, salto avanti, timer, ripresa dello streaming, scorciatoie |
| **Interfaccia sul video** | Popup sul video per categoria (nasconderli non spegne le automazioni), pulsanti e aspetto della barra con anteprima, notifiche |
| **Profili** | Normale (di serie), Notturno (meno messaggi, volume abbassato), Maratona (conto alla rovescia di 5 s, meno conferme), Manuale (nessun cambio automatico). Dopo una modifica il menu scrive «Personalizzato» e offre **Ripristina il profilo** |
| **Centro salute** | Stato reale della scheda, **Verifica tutto** (senza toccare il video), ultimi problemi con il motivo |
| **Cronologia** | Eventi diagnostici (ultimi 300, uguali raggruppati), filtri, esportazione e cancellazione |
| **Statistiche** | Tempo di visione reale (pause e salti non contano), sessioni, episodi completati, intro e titoli saltati; oggi, 7 o 30 giorni; CSV (`;`, si apre in Excel) e JSON reimportabile; azzeramento |
| **Aggiornamenti** | Versione installata e pubblicata, **Cerca aggiornamento**, novità, registro delle versioni |
| **Sostieni** | Ko-fi e **Community e aiuto**: GitHub, Discord, guida, novità, segnala un problema, proponi un'idea |

**Verifica tutto** dà a ogni voce uno di tre esiti: **Funzionante** (verificato adesso o già visto funzionare in questa scheda), **Da verificare** (pronto, ma si saprà solo quando scatta: il cambio episodio lo è finché non ne avviene uno), **Non disponibile** (spento da te, non supportato dalla pagina o in errore, con il motivo «noto» se lo dice il browser o «probabile» se è dedotto).

Il pulsante in basso a sinistra apre il menu in una scheda (più comodo per le statistiche, necessario per importare un file). Le icone piccole in basso a sinistra aprono GitHub, Discord, Ko-fi e la guida.

## Opzioni e valori di serie

| Opzione | Di serie |
|---|---|
| Prossimo episodio automatico, Avvia il nuovo episodio, Parti anche con il browser ridotto a icona | Attive |
| Conto alla rovescia (5, 10, 15, 20 s o cambio immediato) | 10 secondi |
| Chiedi se continuare dopo (1, 2, 3, 5, 10 episodi) | Mai |
| Salta l'intro (nelle serie segnate) | Attivo |
| Salta i titoli di coda (15–120 s prima della fine o personalizzato) | No |
| Timer di spegnimento, con **Abbassa il volume prima** | Spento, dissolvenza attiva |
| Resta a schermo intero, Riparti se lo streaming si blocca, Notifiche sul desktop | Attive |
| Pausa quando cambi scheda | Spenta |

## I pulsanti sul player

| Pulsante sul player | Quando compare | Cosa fa |
|---|---|---|
| **Salta intro** | Prima della fine dell'intro segnata | Salta alla fine dell'intro |
| **+60 s** | Sempre, tranne negli ultimi istanti | Avanti della durata scelta, anche in pausa |
| **Fine intro qui** / **Inizio titoli qui** | Primi / ultimi 10 minuti | Segna intro o titoli per questa serie |
| **Stop a fine episodio** | Sempre | Ferma il video a fine episodio invece di cambiare |
| **?** | Sempre | Guida alle scorciatoie |

Ogni pulsante si spegne in **Interfaccia sul video › Pulsanti sulla barra** (la scorciatoia resta). Intro e titoli si salvano per **titolo della serie**, i titoli come «secondi prima della fine». Il badge mostra **OFF** con l'estensione sospesa e **2/3** quando conta gli episodi di fila.

## Scorciatoie

Controllale in `brave://extensions/shortcuts` (su Chrome `chrome://extensions/shortcuts`).

| Comando | Di serie |
|---|---|
| Attiva o sospendi | **Alt+Shift+K** |
| Salto avanti | **Alt+Shift+→** |
| Salta intro | **Alt+Shift+S** |
| Guida alle scorciatoie | **Alt+Shift+H** |
| Segna fine intro, Segna inizio titoli, Stop a fine episodio | nessuna: sceglila tu |

Il browser non assegna una combinazione già usata da un'altra estensione: il menu (**Riproduzione › Scorciatoie da tastiera**) e la guida segnalano quelle mancanti. Le scorciatoie non fanno nulla mentre scrivi in un campo di testo. **Shift** è **Maiusc**.

## Permessi

Il browser avvisa che l'estensione può **leggere e modificare i dati su tutti i siti**: il sito cambia dominio, quindi l'estensione si aggancia al percorso delle pagine (`/watch/`, `/iframe/`). Agisce solo sulle pagine degli episodi e sul player.

| Permesso | Perché |
|---|---|
| `storage` | Opzioni, serie, timer, statistiche, cronologia |
| `notifications` | Notifiche sul desktop |
| `declarativeNetRequest` | Bloccare il primo caricamento del player, che parte senza permesso di autoplay, così che l'estensione lo rifaccia con il permesso |
| Pagine `*/watch/*`, `*/iframe/*` e player `vixcloud.co`, `vixcloud.cc` | Permesso di autoplay, schermo intero tra episodi, ripresa dello streaming, controllo del player |

Il browser crea nella cartella dell'estensione una sottocartella `_metadata`: è normale (copia precompilata di `rules.json`).

## Aggiornare

1. Menu › **Aggiornamenti** › **Cerca aggiornamento**. Se c'è una versione nuova, leggi le novità e premi **Scarica aggiornamento**.
2. Estrai lo zip **nella stessa cartella** della versione attuale, sostituendo i file.
3. Premi **Ho estratto lo zip: ricarica l'estensione**, poi ricarica la pagina dell'episodio.
4. Riapri il menu: in **Panoramica** compare «Aggiornamento installato» solo se la versione è cambiata davvero.

L'estensione non installa niente da sola e non esegue codice scaricato. Il controllo automatico (una volta al giorno, all'apertura del menu) si spegne in **Aggiornamenti › Preferenze**. A mano: estrai lo zip sopra la cartella e premi l'icona di ricarica in `brave://extensions`. Se una versione chiede permessi nuovi, rimuovi l'estensione e caricala di nuovo: opzioni e statistiche si perdono (prima esporta le statistiche in JSON e reimportale dopo).

## Problemi comuni

Prima di tutto: **Centro salute › Verifica tutto** e **Cronologia › Solo errori**. Spesso il motivo è già scritto lì.

- **«Connessione negata da vixcloud» aprendo gli strumenti per sviluppatori:** protezione del player. In **Sources** premi **Ctrl+F8** e ricarica; apri gli strumenti dal menu del browser (F12 è bloccato).
- **Il player mostra una pagina di errore o non si carica:** probabilmente il sito ha cambiato il percorso delle pagine. Sospendi l'estensione (Alt+Shift+K) per guardare e segnalalo.
- **A fine episodio non succede niente:** controlla **Estensione attiva**, **Prossimo episodio automatico**, che il profilo non sia **Manuale** e che l'icona non mostri **OFF**. La notifica **pulsante non trovato** vuol dire che il sito ha cambiato la barra del player.
- **Non vedo il conto alla rovescia o altri messaggi:** in **Interfaccia sul video › Popup sul video** forse è acceso **Nascondi tutti i popup**. Le automazioni funzionano comunque.
- **Il nuovo episodio parte muto:** non hai mai cliccato sulla pagina: premi play a mano la prima volta. Se parte muto anche a mano, riattiva l'audio dal player (lo ricorda). Volume basso dopo il timer: rialzalo dal player.
- **L'intro non viene saltata:** opzione spenta, intro non segnata per quella serie o episodio ripartito da un punto preciso («continua a guardare»).
- **La barra non compare:** muovi il mouse sul video e controlla che i pulsanti siano accesi.
- **Bloccato a schermo intero:** **Esc** oppure **F11**.
- **Una scorciatoia non fa niente:** guardala nella guida (Alt+Shift+H) e assegnala in `brave://extensions/shortcuts`.
- **Cerca aggiornamento dice «version.json non trovato» o «limite»:** il repository deve essere pubblico; con il limite di GitHub riprova più tardi.
- **Dopo l'aggiornamento «La versione è ancora la …»:** lo zip non è stato estratto nella cartella caricata dal browser (il percorso è in `brave://extensions`).
- **«Cambio episodio non riuscito»:** il clic su «prossimo episodio» non ha avuto effetto due volte: premilo tu o ricarica la pagina.
- **«Player su un dominio non supportato» o «pagina dell'episodio senza player»:** il sito ha spostato o cambiato il player: l'estensione va aggiornata.
- **Non arrivano le notifiche:** controlla **Notifiche sul desktop** nel menu e le notifiche del browser nel sistema operativo.
- **Importare le statistiche dal popup non va:** la scelta del file chiude il popup: usa **Importa da una scheda**.
- **In console «A listener indicated an asynchronous response…»:** viene da un'altra estensione; quelli di Keep Watching iniziano con `[Keep_Watching]`.

Altri casi, lato tecnico: [docs/SITE_NOTES.md](SITE_NOTES.md#risoluzione-dei-problemi-lato-tecnico).

## Limiti noti

- Solo StreamingCommunity con il player su vixcloud.co o vixcloud.cc: se il player cambia dominio serve una versione nuova (il Centro salute lo dice per nome).
- L'estensione vede solo gli effetti degli errori del player sul video, non si accorge di un'immagine ferma con il tempo che avanza e non riconosce intro e titoli dalle immagini. Due serie con lo stesso titolo condividono i segni.
- Il primo avvio con audio richiede un tuo click: è una regola del browser e non viene aggirata. Con la scheda nascosta il browser rallenta i timer.
- Le funzioni dalla 1.5 in poi sono provate su un sito di prova; la prova completa sul sito reale è in [docs/TEST_PLAN.md](TEST_PLAN.md#prova-a-mano-sul-sito-reale).
