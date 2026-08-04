# 4 — Blueprint: ricostruirlo in proprio

La skill mostrata nel reel non usa niente di irriproducibile. Questo è il pattern, utile
sia per capire cosa si sta comprando sia come progetto riutilizzabile in altri domini.

## Pipeline

```
[1] INGESTION          X API (o lista curata) → post grezzi + metadati
        ↓                thread ricostruiti, retweet/quote risolti
[2] NORMALIZZAZIONE    estrazione ticker ($AXTI, "AXT Inc.", "AXT")
        ↓                dedup, risoluzione alias, filtro rumore
[3] STANCE CLASSIF.    LLM → {bullish, bearish, neutral, non-opinione}
        ↓                + confidenza + estratto della motivazione + link fonte
[4] STORICO            append-only per (ticker, data) → evoluzione della posizione
        ↓                rilevamento cambi di opinione
[5] PRESENTAZIONE      dashboard con viste giorno/settimana/mese/trimestre
                         + Q&A in linguaggio naturale sopra lo storico
```

## Il punto difficile è lo step 3

Tutto il resto è ingegneria ordinaria. La classificazione della stance su testo finanziario
social è dove il sistema vive o muore, per tre motivi:

- **ironia e gergo.** Il registro WSB (`printing`, `bagholding`, `to the moon`, sarcasmo sul
  proprio drawdown) inverte spesso la polarità letterale.
- **opinione vs menzione.** "Anche $NVDA ha riportato ieri" non è una posizione. Un classificatore
  ingenuo la conta come segnale.
- **contesto multi-post.** La tesi vive in un thread; il singolo post estratto fuori contesto
  può dire l'opposto.

**Mitigazioni che vale la pena implementare:**
- classificare a livello di **thread**, non di post singolo;
- imporre output strutturato con **confidenza obbligatoria** e scartare sotto soglia, invece
  di forzare sempre un'etichetta;
- richiedere sempre l'**estratto testuale** che giustifica l'etichetta (rende auditabile ciò
  che nel prodotto commerciale non lo è);
- costruire un **gold set annotato a mano** di 200-300 post e misurare l'accuratezza reale
  prima di fidarsi di qualunque aggregato;
- classe esplicita **`non-opinione`** per separare menzione da posizione.

## Costo indicativo

| Voce | Ordine di grandezza |
|---|---|
| Accesso X API (tier base) | il costo dominante — verificare il tier attuale |
| Inferenza LLM su ~100-300 post/giorno | pochi $/mese con un modello piccolo per il primo passaggio |
| Hosting dashboard | trascurabile (statico + job schedulato) |

Con un'architettura a due stadi — modello piccolo per filtrare le non-opinioni, modello grande
solo sui post che contengono davvero una posizione — il costo di inferenza scende di un ordine
di grandezza. Il confronto rilevante non è con i 520 $/anno della skill: è con il tempo che
serve a costruirlo e mantenerlo.

## Riferimento già pubblico

Esiste una versione documentata e aperta della stessa idea, utile come punto di partenza:
[Starting From a Viral X Influencer, I Built an Automated Trading System That Tracks Social
Signals in Real Time](https://blog.mathquant.com/2026/07/06/starting-from-a-viral-x-influencer-i-built-an-automated-trading-system-that-tracks-social-signals-in-real-time.html) (FMZ Quant, luglio 2026).

## Dove questo pattern rende di più

Fuori dalla finanza, con lo stesso codice e rischio molto minore:

- **voice of customer** — stance su feature/release da forum, issue, recensioni;
- **monitoraggio competitivo** — posizionamento pubblico dei competitor nel tempo;
- **community tecniche** — adozione e sentiment su framework e tool;
- **osservatorio interno** — evoluzione di posizioni tecniche in thread lunghi.

In tutti questi casi un errore di classificazione costa una correzione. In finanza costa denaro.

> ⚠️ Materiale tecnico ed educativo. Non è consulenza finanziaria.
