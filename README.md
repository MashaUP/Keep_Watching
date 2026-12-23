<img src="icons/icon128.png" width="72" align="left" alt="">

# Keep Watching

**Finisce un episodio, parte il prossimo. Con l'audio, senza toccare niente.**

[![Controlli](https://github.com/MashaUP/Keep_Watching/actions/workflows/ci.yml/badge.svg)](https://github.com/MashaUP/Keep_Watching/actions/workflows/ci.yml)
[![Licenza MIT](https://img.shields.io/badge/licenza-MIT-lightgrey)](LICENSE)
![Chrome e Brave](https://img.shields.io/badge/Chrome_e_Brave-Manifest_V3-4285F4?logo=googlechrome&logoColor=white)

![Il conto alla rovescia sul player: Annulla o Vai ora](docs/images/conto-alla-rovescia.webp)

Estensione per Chrome e Brave che completa il player di StreamingCommunity: cambia episodio da sola, salta intro e titoli, si spegne quando ti addormenti e fa ripartire lo streaming se si blocca. Versione 1.6.1.

> [!IMPORTANT]
> **StreamingCommunity non è un servizio autorizzato.** In Italia viene bloccato periodicamente e la legge prevede sanzioni per chi guarda contenuti pirata. Keep Watching non contiene, non cerca e non collega video, e non aggira blocchi: agisce solo sul player della pagina che hai aperto tu. Come usarla è responsabilità tua.

## Cosa fa

| Funzione | Come si comporta |
|:--|:--|
| ⏭️ **Cambia episodio** | Conto alla rovescia sul video con **Annulla** e **Vai ora**, anche a schermo intero e con la finestra ridotta a icona. Sull'ultimo episodio si ferma. |
| ✂️ **Salta intro e titoli** | Premi una volta **Fine intro qui** e **Inizio titoli qui**: vale per tutta la serie. |
| 🌙 **Si spegne da sola** | Dopo un tempo, a fine episodio o a fine stagione, abbassando il volume negli ultimi 30 secondi. Oppure ti chiede se continuare dopo N episodi. |
| 🔁 **Riprende lo streaming** | Se il video resta fermo 12 secondi fa un piccolo salto; se non basta ricarica dal secondo in cui eri. |
| 📊 **Tiene il conto** | Tempo di visione vero, episodi, intro saltate: solo sul tuo computer, esportabile in CSV e JSON. |
| 🩺 **Dice cosa non va** | Il **Centro salute** controlla ogni parte e scrive il motivo; la **Cronologia** racconta cosa è successo. |

<p>
<img src="docs/images/menu-panoramica.webp" width="32%" alt="Menu: panoramica con lo stato della scheda">
<img src="docs/images/menu-centro-salute.webp" width="32%" alt="Menu: centro salute">
<img src="docs/images/menu-statistiche.webp" width="32%" alt="Menu: statistiche di visione">
</p>

<sub>Schermate fatte su un sito di prova: il titolo e il video sono inventati.</sub>

## Installazione

1. Scarica `Keep_Watching-1.6.1.zip` dalla radice del repository ed estrailo in un posto dove resta: il browser legge la cartella ogni volta.
2. Apri `chrome://extensions` (o `brave://extensions`) e attiva **Modalità sviluppatore**.
3. **Carica estensione non pacchettizzata** e scegli la cartella `Keep_Watching`.
4. Dall'icona del puzzle fissa Keep Watching con la puntina.

**Il primo clic è tuo.** Il browser lascia partire l'audio da solo solo dopo un tuo clic sulla pagina: apri l'episodio e premi play una volta, poi fa tutto l'estensione.

Per aggiornare: menu › **Aggiornamenti** › **Cerca aggiornamento**. Lo zip si estrae sopra la cartella attuale, poi si ricarica l'estensione e la pagina dell'episodio ([passo per passo](docs/GUIDA.md#aggiornare)).

## Uso in tre righe

1. Premi play. A fine episodio compare il conto alla rovescia e parte il prossimo.
2. La prima volta con una serie muovi il mouse sul video e segna intro e titoli.
3. Se pensi di addormentarti: profilo **Notturno** e un timer.

| Scorciatoia | Cosa fa |
|:--|:--|
| **Alt+Shift+K** | Attiva o sospendi |
| **Alt+Shift+→** | Salto avanti, da 15 a 90 secondi |
| **Alt+Shift+S** | Salta intro |
| **Alt+Shift+H** | Guida sul player |

Menu, opzioni, profili e tutti i pulsanti: [**docs/GUIDA.md**](docs/GUIDA.md).

## Qualcosa non va?

Prima di tutto **Centro salute › Verifica tutto**: spesso il motivo è già scritto lì. Poi guarda i [problemi comuni](docs/GUIDA.md#problemi-comuni). Se serve, apri una segnalazione da **Sostieni › Segnala un problema** allegando **Cronologia › Esporta JSON**: non contiene cookie, token o indirizzi completi, ma può contenere il nome della serie.

## Permessi e privacy

Il browser avvisa che l'estensione può leggere e modificare i dati su **tutti i siti**: StreamingCommunity cambia dominio, quindi Keep Watching riconosce il percorso delle pagine (`/watch/`, `/iframe/`) e il player su `vixcloud.co` o `vixcloud.cc`. Altrove non fa nulla. Il perché di ogni permesso è [nella guida](docs/GUIDA.md#permessi).

Nessuna telemetria. Le uniche richieste proprie vanno a GitHub, per gli aggiornamenti, senza cookie né dati: [SECURITY.md](SECURITY.md).

## Sviluppo

```bash
npm ci
npm test            # controlli, ESLint, test di unità
npm run test:e2e    # Chrome vero su un sito finto (servono Python, Playwright e ffmpeg)
```

[Architettura](docs/ARCHITECTURE.md) · [Piano di test](docs/TEST_PLAN.md) · [Note sul sito](docs/SITE_NOTES.md) · [Rilascio](docs/RELEASE.md) · [Cose da fare](TODO.md) · [Novità](CHANGELOG.md)

Le funzioni di base sono verificate sul sito reale, quelle dalla 1.5 in poi su un sito di prova con la stessa struttura. Edge e gli altri Chromium non sono provati, Firefox non è supportato.

---

[Discord](https://discord.gg/EPsbQCuAkx) · [Ko-fi](https://ko-fi.com/mashaup) · [Licenza MIT](LICENSE). Progetto personale, non affiliato a StreamingCommunity né a JW Player.
