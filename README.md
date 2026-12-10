# SVT Polito 2026: manuale di Security Verification and Testing

Manuale in LaTeX, scritto da studenti, del corso **Security Verification and Testing** del Politecnico di Torino
(A.A. 2026/27, Prof. Riccardo Sisto e Prof. Cataldo Basile; laboratori anche con Rosario Rizza).

## Cosa fa questa repository

Raccoglie i **sorgenti LaTeX** di un manuale che segue il corso lezione per lezione, e una **GitHub Action** che a
ogni modifica lo compila e pubblica il PDF. In pratica:

- **legge il corso in due modi:** un *diario* in ordine cronologico (cosa è stato detto in ogni lezione) e un
  *manuale* per argomento (lezioni e slide riorganizzate per tema);
- **accompagna i laboratori** con contesto, metodo e insidie, senza le soluzioni;
- **aiuta a ripassare** con mappe concettuali, schede, quiz ed esercizi con soluzioni;
- **si aggiorna** man mano che il corso va avanti. Il PDF si rigenera da solo, senza che nessuno debba compilarlo.

Argomenti: security assessment e vulnerabilità (CVE, CWE, CVSS), formal specification e verification, verifica
di protocolli con ProVerif, certificazione, static analysis, vulnerabilità del software in C e Java,
vulnerability assessment e penetration testing, binary exploitation, analisi dinamica, fuzzing e concolic
execution, software protection.

## 📄 Scarica il PDF

**[⬇️ Manuale_SVT.pdf](https://github.com/PaoSte/SVT_Polito_2026/releases/download/latest/Manuale_SVT.pdf)**:
è sempre l'ultima versione, nella release [`latest`](https://github.com/PaoSte/SVT_Polito_2026/releases/tag/latest).

Il PDF non è nel repository. Lo genera il workflow `.github/workflows/manuale.yml` a ogni push su `main` che tocca
`manuale/`; il titolo della release riporta la data e il commit da cui è stato compilato. Se la compilazione
fallisce, l'errore compare nella scheda *Actions* e resta disponibile il PDF precedente. Per rigenerarlo a mano:
*Actions → Manuale PDF → Run workflow*.

> ⚠️ **Non è materiale ufficiale.** Sono appunti rielaborati e possono contenere errori: per l'esame fanno fede le
> slide e le indicazioni dei docenti. Le parti aggiunte da noi, cioè non dette a lezione e non presenti nelle
> slide, sono sempre in un riquadro viola **"Integrazione – non dal corso"**. I punti incerti sono nei riquadri
> arancioni **"Da verificare"**.

## Contenuto del manuale

| Parte | Contenuto |
|---|---|
| **I. Diario delle lezioni** | Una voce per lezione: sintesi, avvisi pratici, contenuti, punti segnalati per l'esame. |
| **II. Manuale del corso** | Un capitolo per argomento che unisce lezioni e slide, con rimandi al diario e frammenti di codice. |
| **III. Laboratori** | Per ogni lab: contesto, consegna (parafrasata), teoria, metodo, insidie, checklist. Niente soluzioni. |
| **IV. Schemi di ripasso** | Mappe concettuali e schede "quale tecnica quando". |
| **V. Quiz ed esame** | Formato dell'esame e regole del corso, mappa lezioni ↔ slide, quiz per argomento, esercizi con soluzioni. |
| **Appendice** | Glossario e acronimi inglese–italiano. |

### Capitoli del manuale (Parte II)

| # | Capitolo | # | Capitolo |
|---|---|---|---|
| 01 | Security assessment | 08 | Binary exploitation |
| 02 | Formal specification | 09 | Static analysis |
| 03 | Formal verification | 10 | Vulnerabilità del C |
| 04 | Verifica di protocolli (ProVerif) | 11 | Vulnerabilità di Java |
| 05 | Vulnerability assessment | 12 | Analisi dinamica |
| 06 | Vulnerabilità del software | 13 | Fuzzing e concolic execution |
| 07 | Security certification | 14 | Software protection |

### Laboratori (Parte III)

1. Vulnerability assessment (nmap, GVM, Metasploit)
2. ProVerif
3. Binary exploitation
4. Static analysis del C
5. angr

## Stato attuale

Coperte tutte le **25 lezioni registrate**, dal 22/09 al 02/12/2026:

- **Diario:** 24 voci (le due lezioni del 30/09, una di Sisto e una di Basile, sono in un'unica voce).
- **Manuale:** 14 capitoli, uno per deck di slide più quello su Java. Il capitolo su Java copre per ora solo la
  lezione del 01/12: il deck non è ancora disponibile e l'argomento continua dopo il 02/12.
- **Laboratori:** 5 capitoli. Solo il Lab 3 si basa sul testo ufficiale.
- **Ripasso ed esame:** mappe, schede, formato dell'esame, oltre 150 domande di quiz, esercizi, glossario.

Le CTF non sono trattate, perché sono individuali e valutate.

## Struttura del repository

```
SVT_Polito_2026/
├── README.md
├── .gitignore              whitelist: entrano solo i sorgenti .tex, latexmkrc e il workflow
├── .github/workflows/
│   └── manuale.yml         compila il manuale e pubblica il PDF nella release "latest"
└── manuale/
    ├── main.tex            documento principale: ordine delle parti e degli \input
    ├── preambolo.tex       pacchetti, riquadri (esame, integrazione, verifica, …), stile del codice, macro
    ├── premessa.tex        "Come leggere questo manuale": legenda e fonti
    ├── latexmkrc           configurazione di latexmk (output in build/)
    ├── lezioni/            Parte I   – una lezione per file, AAAA-MM-GG.tex (+ _template.tex)
    ├── manuale/            Parte II  – un capitolo per argomento, NN-argomento.tex
    ├── laboratori/         Parte III – lab-NN-nome.tex
    ├── ripasso/            Parte IV  – mappe.tex, schede.tex
    ├── esame/              Parte V   – formato.tex, quiz.tex, esercizi.tex
    └── appendice/          glossario.tex
```

### Riquadri (definiti in `preambolo.tex`)

| Riquadro | Uso |
|---|---|
| `esame[titolo]` (rosso) | punto indicato dal docente come rilevante per l'esame |
| `integrazione[titolo]` (viola) | contenuto aggiunto dai redattori, **non dal corso** |
| `verifica` (arancione) | informazione non confermata: da controllare |
| `nota[titolo]` (grigio) | nota generica, fonti |
| `soluzione[titolo]` (verde) | soluzioni di quiz ed esercizi |
| `definizione`, `esempio`, `attenzione`, `sintesi` | riquadri didattici con contenuti del corso |
| `\dacompletare{…}` (giallo) | parte ancora da scrivere |
| `\lezione{data}{titolo}{docenti}{argomenti}` | intestazione di una voce del diario |
| `\fonti{lezioni}{slide}` | fonti all'inizio di un capitolo tematico |
| `domanda[tema]` + `opzioni`, `\rif{AAAA-MM-GG}{GG/MM}` | domande dei quiz e rimando cliccabile alla lezione |
| `lstlisting` | codice: Python di default, `[style=c]` per C, `[style=sh]` per la shell |

## Come compilare

Per leggere il manuale basta il PDF della release. Compila in locale solo se modifichi i sorgenti.

**In locale (macOS):**

```sh
brew install --cask mactex-no-gui            # una volta (~5 GB; chiede la password)
eval "$(/usr/libexec/path_helper)"           # oppure riapri il terminale
cd manuale && latexmk                        # PDF in manuale/build/main.pdf
```

`latexmkrc` imposta pdfLaTeX e la cartella `build/`, esclusa da git. Alternativa leggera: `brew install tectonic`,
poi `cd manuale && mkdir -p build && tectonic -X compile main.tex --outdir build`. Su Linux si usa TeX Live
(`texlive-full`), su Windows MiKTeX.

**Su Overleaf:** crea uno zip della cartella `manuale/`, poi *New Project → Upload Project*. Il documento principale
è `main.tex`, il compilatore pdfLaTeX.

## Da dove nasce il contenuto

Il manuale è ricavato dalle registrazioni delle lezioni, confrontate con le slide:

```
registrazione → audio ottimizzato per ASR → trascrizione (Whisper) → bozza LaTeX → revisione → commit
```

1. **Audio:** dal video si estrae l'audio in FLAC mono a 16 kHz, con filtro passa-alto, riduzione del rumore e
   normalizzazione (ffmpeg).
2. **Trascrizione:** Whisper `large-v3-turbo` (mlx-whisper) in locale su Apple Silicon. Si riparano i loop del
   modello e si tolgono riempitivi e parti non utili.
3. **Diario:** per ogni lezione si scrive `lezioni/AAAA-MM-GG.tex` dalla trascrizione, confrontata con le slide.
   Numeri e formule si prendono **sempre** dalle slide.
4. **Manuale, laboratori, ripasso, quiz:** si aggiornano partendo da diario e slide. Ciò che non viene dal corso va
   nei riquadri `integrazione`.
5. **Controllo:** il documento deve compilare senza errori né riferimenti indefiniti. Si rilegge, poi si fa commit.

**Registrazioni, audio, trascrizioni, slide e materiale dei lab non sono e non saranno nel repository**, per il
diritto d'autore dell'ateneo e dei docenti. Il `.gitignore` è una whitelist che lascia entrare solo i sorgenti.

## Come contribuire

- Correzioni e aggiunte sono benvenute: crea un branch (`git checkout -b fix/cvss`), fai le modifiche, compila e
  apri una pull request. Per una segnalazione veloce basta una *issue*.
- **Nuova lezione:** copia `lezioni/_template.tex` in `lezioni/AAAA-MM-GG.tex` e aggiungi
  `\input{lezioni/AAAA-MM-GG}` in `main.tex`, in ordine cronologico.
- Scrivi in italiano, lasciando in inglese i termini tecnici del corso. Virgolette ``` ``…'' ```.
- Indica sempre la fonte. Ciò che non viene da lezioni o slide va in `integrazione`, i dubbi in `verifica`.
- Non caricare slide, PDF, registrazioni o trascrizioni. Non pubblicare nomi di altri studenti né voti.
