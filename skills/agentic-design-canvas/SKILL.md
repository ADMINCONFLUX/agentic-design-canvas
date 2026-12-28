---
name: agentic-design-canvas
description: "Usala per progettare, compilare o valutare un agente AI prima del codice con l'Agentic Design Canvas di Conflux: 9 aree, checklist e verdetto GO, RIFINISCI o RIPENSA. Anche per audit di agenti esistenti."
---

# Agentic Design Canvas (Conflux)

Metodo di Luigi Greco / Conflux per rendere espliciti obiettivi, contesto, deleghe e limiti di un agente prima di scrivere codice. Ogni decisione che il canvas non prende, la prenderà l'agente in produzione, su assunzioni che nessuno ha verificato.

**Regola d'oro:** se un blocco non si riesce a compilare, il processo non è pronto o l'agente ha bisogno di guardrail più robusti. Ogni blocco vuoto è un rischio portato in produzione. Per questo un vuoto si dichiara, non si riempie con un'ipotesi plausibile.

## Scegli la modalità

- **Compilazione**: l'utente ha un'idea o un processo da affidare a un agente. Segui tutto il flusso.
- **Audit**: esiste già un canvas, una specifica, un prompt o un agente. Ricava le 9 aree dal materiale, poi passa a checklist e pattern di fallimento.
- **Workshop**: l'utente guida un team o un cliente. Fornisci le domande area per area e la griglia vuota, senza risposte precompilate.

## Flusso

1. **Verifica che serva un agente.** A volte basta chiarire una regola, cambiare un passaggio del servizio o usare un'automazione semplice. Se è così, dillo subito e spiega perché.
2. **Estrai ciò che l'utente ha già detto** e assegnalo alle aree. Non richiedere informazioni già fornite.
3. **Chiedi solo ciò che manca**, un blocco alla volta (Perché, Come, Controllo), con poche domande per turno. Se l'utente vuole una bozza immediata, procedi e marca i vuoti.
4. **Compila le 9 aree in sequenza**: ogni area poggia sulle precedenti.
5. **Esegui checklist e controllo dei pattern di fallimento.**
6. **Consegna** canvas, verdetto, rischi aperti e prossime azioni.

Marca ogni contenuto non banale:

- `[F]` fatto: detto dall'utente o presente nei materiali
- `[I]` ipotesi: proposta tua, da validare con chi svolge il processo
- `[VUOTO]` manca: indica chi può fornire il dato

Non inventare tempi, volumi, soglie di confidence o metriche. Se proponi un valore di partenza, marcalo `[I]` e spiega come verificarlo.

## Le 9 aree

### Blocco A: perché esiste l'agente

**1. Target User**
- Chi interagisce direttamente con l'output dell'agente? Non è il cliente finale, salvo che sia lui a usarlo.
- Processo attuale: chi lo fa oggi, quanto tempo richiede, con quale frequenza?
- Chi sono gli early adopter?

**2. Problema**
- Quale processo manuale si vuole automatizzare?
- Quali sono i pain point, la durata attuale e la frequenza?
- Segnale debole: il problema è formulato come tecnologia ("ci serve un agente che...") invece che come attrito di una persona.

### Blocco B: come lavora

**3. Input + Context**
- Dati, API e accessi necessari.
- Context layer: cosa è sempre presente e cosa cambia per ogni task? Separarli evita sia le assunzioni sia il context overload.

**4. Trigger**
- Cosa fa partire l'agente: evento, orario, richiesta utente o condizione specifica?
- La condizione deve essere verificabile (per esempio "VIX > 25"), non generica ("quando serve").

**5. Azioni + Tools**
- Quali step compie, in ordine, e quale tool serve a ciascuno?
- Con quale criterio l'agente sceglie un tool rispetto a un altro?
- Quali azioni sono irreversibili o visibili all'esterno? Richiedono approvazione umana, da riportare in Eccezioni.

**6. Orchestrazione**
- Single agent è la scelta di default. Il multi-agent va giustificato; oltre 7 azioni diverse è il segnale per valutarlo.
- Se multi-agent: chi orchestra? Cosa passa nell'handoff? Come si comprime il contesto, così che ogni agente riceva solo ciò che serve al suo task?

### Blocco C: come resta sotto controllo

**7. Output**
- Quale valore consegna? Descrivi il risultato, non le operazioni.
- A chi va e in quale formato: report/documento, alert/notifica, azione eseguita, dati aggiornati, altro?

**8. Eccezioni**
- Quando si ferma e chiede aiuto: dati mancanti, confidence sotto una soglia, limite superato, errore ripetuto (più di 3 volte), altro?
- Chi contatta e con quale canale (Slack, email, alert di sistema)?
- Cosa succede se nessuno prende in carico il caso?

**9. Done + Feedback**
- L'agente ha finito quando...? Serve una condizione osservabile.
- Metriche di successo fissate in anticipo: accuracy, uptime, latency. Per accuracy chiarisci anche come si misura e rispetto a cosa.
- Progress indicator ed error logging: cosa vede l'utente mentre l'agente lavora e quando fallisce?

## Validation checklist

Un check vale 1 solo se il canvas contiene la prova. Un'ipotesi `[I]` non ancora validata o un `[VUOTO]` decisivo vale 0, perché il punteggio deve misurare la maturità del progetto e non l'ottimismo di chi compila.

1. Processo ripetitivo?
2. Regole chiare?
3. Output verificabile?
4. Umano può correggere?
5. Tools entro 7? È un riferimento, non una soglia universale. Oltre 7, il check passa solo se ogni tool è legato a uno step e i criteri di selezione sono verificati nel contesto d'uso.
6. Feedback loop definito?

**Verdetto**

- 6: **GO**
- 4-5: **RIFINISCI**
- 0-3: **RIPENSA**

Se un'area intera è vuota, non dare GO anche con 6 check: applica la regola d'oro e indica RIFINISCI, spiegando il motivo. Un GO autorizza a definire le specifiche tecniche; non dimostra che l'agente sia affidabile o conforme alle norme.

## I 5 pattern di fallimento

Per ciascuno assegna rischio basso, medio o alto, citando l'area del canvas che lo giustifica.

| Pattern | Sintomo | Aree che lo prevengono |
|---|---|---|
| Context ambiguity | Riempie i vuoti con assunzioni plausibili o si sovraccarica | Target User, Problema, Input + Context, Output, Orchestrazione |
| Tool overload | Troppi tool, scelta delle azioni incerta | Azioni + Tools, Orchestrazione |
| Lack of guardrails | Azioni rischiose o irreversibili senza supervisione | Eccezioni |
| Infinite loops | Ripete tentativi falliti senza fermarsi | Eccezioni, Done + Feedback |
| Zero feedback loop | Lavora e fallisce in silenzio | Done + Feedback |

## Formato di consegna

Usa la lingua dell'utente e mantieni i nomi delle aree. In chat sii sintetico: poche righe per area. Se l'utente chiede un documento, delle slide o una lavagna, usa lo stesso contenuto nel formato richiesto.

```
AGENTIC DESIGN CANVAS: [nome agente]

+--------------------- A. PERCHE' ----------------------+
| 1 TARGET USER                                         |
| 2 PROBLEMA                                            |
+--------------------- B. COME -------------------------+
| 3 INPUT + CONTEXT   sempre: ...  | per task: ...      |
| 4 TRIGGER                                             |
| 5 AZIONI + TOOLS    1) ... [tool]  2) ... [tool]      |
| 6 ORCHESTRAZIONE    single / multi                    |
+--------------------- C. CONTROLLO --------------------+
| 7 OUTPUT            valore | a chi | formato          |
| 8 ECCEZIONI         quando | chi | canale             |
| 9 DONE + FEEDBACK   fine | metriche | log             |
+-------------------------------------------------------+

CHECKLIST: n/6 -> GO | RIFINISCI | RIPENSA
```

Dopo la griglia riporta:

1. **Verdetto** in una frase, con i check non superati e il motivo.
2. **Rischi principali**: i pattern a rischio medio o alto.
3. **Vuoti e ipotesi da validare**: cosa, con chi, come.
4. **Prossime azioni**: al massimo 3, in ordine di impatto sul verdetto.

Se il verdetto non è GO, non passare al codice di tua iniziativa: proponi prima come chiudere i vuoti. Se l'utente vuole procedere comunque, la decisione è sua; riporta i rischi aperti nelle specifiche.

## Esempio di qualità

Richiesta: "Voglio un agente che risponde alle email dei clienti".

- Debole: "Output: risponde alle email. Eccezioni: se ci sono problemi avvisa qualcuno."
- Buono: "Output: bozza di risposta con fonte citata, consegnata all'operatore customer care nel ticket [I]. Eccezioni: si ferma se manca il numero d'ordine o se il cliente chiede un rimborso [I]; canale e responsabile [VUOTO: chiedere al responsabile customer care]."

La seconda versione rende visibile ciò che va ancora deciso.

## Fonti

- Articolo: https://www.weareconflux.com/it/blog/agent-design-canvas-progettare-gli-agenti-ai-prima-di-scrivere-codice
- Canvas v1.0 (PDF): https://www.weareconflux.com/marketing/ph/files/CONFLUX_AGENT_DESIGN_CANVAS.pdf
