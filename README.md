# Identità Digitale

Progetto di **Educazione Civica e TPS** — Milani & Bettinelli

Sito web che racconta i **pro e i contro dell'identità digitale** pubblicato automaticamente su **GitHub Pages** tramite una pipeline di **GitHub Actions**.

## Link

- **Repository GitHub:** https://github.com/Alessandro-Milani/Progetto_Pipeline_Milani_Bettinelli
- **Sito pubblicato:** https://alessandro-milani.github.io/Progetto_Pipeline_Milani_Bettinelli/
- **Guida PDF:** https://alessandro-milani.github.io/Progetto_Pipeline_Milani_Bettinelli/guida-identita-digitale.pdf

In caso di refusi delle push su bettinelli fare ctrl+f5 per forzare l'update della pagina ignorando la cache locale 

## Obiettivo

Comunicare al target in modo chiaro che cos'è l'identità digitale, come funzionano SPID e CIE e quali sono vantaggi e rischi del loro utilizzo, soprattutto in relazione ai social network. Il sito illustra inoltre le nostre opinioni e pareri al riguardo dell'identità digitale.

## Target e messaggio chiave

- **Target:** studenti e adolescenti tra i **14 e i 18 anni**, in particolare chi si avvicina ai primi servizi digitali e ai social network.
- **Messaggio chiave:** *"L'identità digitale ha lo stesso valore della tua carta d'identità fisica: ti conduce ai servizi essenziali e riduce i profili falsi, ma usarla senza consapevolezza espone i tuoi dati personali."*
- **Struttura e formato:** pagina unica con navigazione interna, sezioni schematiche, card, tabelle comparative, quiz interattivo e riepilogo finale scaricabile in PDF.
- **Azione finale lasciata all'utente:** scaricare la guida PDF, inquadrare il QR Code per aprire il sito dal telefono volendo e applicare le 4 regole pratiche nella vita quotidiana.

### Perché queste scelte

Il target è composto da ragazzi che usano già il telefono e i social, ma probabilmente non conoscono ancora a fondo SPID, CIE e il Regolamento eIDAS. Per questo il sito:

- parte dalle **opinioni a freddo** dei due autori, per rendere il tema vicino a chi legge;
- spiega prima i concetti tecnici di base (Identity Provider, Service Provider, livelli di sicurezza) con parole semplici;
- affianca **pro e contro** in due colonne, per mostrare che l'identità digitale non è né "tutta buona" né "tutta cattiva";
- usa un **quiz interattivo** per verificare subito quello che si è capito;
- si chiude con un'**azione concreta**: scaricare la guida PDF e usare il QR Code.

## Contenuti del sito

1. **Opinioni a freddo** — i pensieri iniziali dei due autori prima della ricerca.
2. **Conoscenze base** — che cos'è l'identità digitale, differenza tra Identity Provider e Service Provider.
3. **Livelli eIDAS** — livello 1 (basso), livello 2 (significativo), livello 3 (elevato).
4. **Architettura e privacy** — identità federata (SPID) e identità decentralizzata (EUDI Wallet).
5. **Pro e contro** — vantaggi e rischi dell'identità digitale, in particolare sui social.
6. **Confronto SPID vs CIE** — tabella comparativa tra i due strumenti italiani.
7. **4 regole pratiche** — anti-phishing, minimizzazione dei dati, segretezza di PIN/OTP, separazione tra identità legale e account social.
8. **Mini-quiz** — 4 domande con punteggio immediato.
9. **Azione finale** — download PDF, stampa, QR Code e link ai siti ufficiali.

## La pipeline GitHub Actions

Il workflow si trova in `.github/workflows/pages-publish.yaml`.

### Quando parte e con quali permessi

- Parte a ogni `push` sui branch `main` o `bettinelli` (`bettinelli` è stato usato come branch di prova, visto che è relativo a uno dei controlli, ma il sito definitivo viene pubblicato da `main`).
- Ha `concurrency` con `cancel-in-progress: true`: se arriva un nuovo push sullo stesso branch, il run precedente viene annullato per evitare pubblicazioni fuori ordine.
- I permessi sono: `contents: write` (per aggiornare il PDF nel repository), `pages: write`, `id-token: write`, `actions: read`.

### Passaggi della pipeline

| Passaggio | Cosa fa | Se fallisce |
| --- | --- | --- |
| **Checkout** | Copia il repository sul runner con `fetch-depth: 0` | Il job si interrompe |
| **Setup Pages** | Configura GitHub Pages con `actions/configure-pages@v5` | Il job si interrompe |
| **Titolo rosso su branch bettinelli** | Modifica solo sul branch di prova il colore del titolo `h1` | Non viene eseguito su `main` |
| **Data e commit nel footer** | Sostituisce i segnaposto `__DATA__` e `__COMMIT__` con la data di pubblicazione (`Europe/Rome`) e i primi 7 caratteri del commit | Il job si interrompe |
| **Minifica HTML** | Comprime `index.html` con `html-minifier-terser` (`--collapse-whitespace --remove-comments`) prima della pubblicazione | Il job si interrompe: il sito non viene pubblicato |
| **Genera QR Code** | Crea `qrcode.png` con il link del sito pubblicato | Il job si interrompe: il sito non viene pubblicato |
| **Genera PDF** | Genera `guida-identita-digitale.pdf` da `index.html` con Chrome headless e lo salva nel repository con un commit automatico del bot (`git pull --rebase --autostash` prima del push) | Il job si interrompe: il sito non viene pubblicato |
| **Controlla link e risorse** | `linkinator` verifica i link a `index.html`, PDF, QR Code e alle fonti esterne (escluso il dominio `cartaidentita.interno.gov.it`, instabile sui runner) | Non blocca il deploy (`continue-on-error: true`) per non fermare la pubblicazione se un sito esterno è temporaneamente irraggiungibile |
| **Upload artifact** | Impacchetta la cartella del sito con `actions/upload-pages-artifact@v3` | Il deploy non parte |
| **Deploy to GitHub Pages** | Pubblica l'artifact con `actions/deploy-pages@v4` nell'ambiente `github-pages` | Il sito rimane alla versione precedente |

### Perché questa pipeline

Oltre alla semplice pubblicazione su GitHub Pages, la pipeline aggiunge passaggi che **migliorano** il sito prima del deploy:

- aggiorna automaticamente data e commit nel footer, così il visitatore vede l'ultima versione pubblicata;
- minifica l'HTML per ridurre il peso della pagina;
- genera automaticamente il QR Code e la guida PDF, senza doverli preparare a mano;
- controlla che i link locali e le fonti non siano rotti.

I passaggi critici (minificazione, generazione QR Code e PDF) bloccano il job `build` se falliscono: `deploy` ha `needs: build`, quindi il sito non viene pubblicato se qualcosa va storto.

## Uso dell'intelligenza artificiale

Strumenti di IA utilizzati:

- **Gemini** — Stesura del modello del sito web.
- **OpenCode** — revisione e correzione del workflow GitHub Actions, debug della pipeline e stesura del modello README.

Prompt principali (sintesi):

- *sulla base dei miei appunti innanzitutto verifica cosa potrrei integrare all'interno e poi creami il sito inerente all'identità digitasle sulla base delgi appunti aggiornati da te.cosa importante includi gli id che servono per generare il file pdf contenente solo le conoscienze base che servono al lettore*

## Struttura del repository

```text
.
├── .github/
│   └── workflows/
│       └── pages-publish.yaml   # pipeline di build e deploy
├── index.html                    # sito web (pagina unica)
├── guida-identita-digitale.pdf   # guida PDF aggiornata dalla pipeline
└── README.md                     # questo file
```

Il QR Code (`qrcode.png`) viene generato dalla pipeline durante il deploy e incluso direttamente nel sito pubblicato.
