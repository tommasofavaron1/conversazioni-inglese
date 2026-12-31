---
name: log-speaking-session
description: >-
  Archivia, analizza e sincronizza su GitHub una nuova sessione di speaking in inglese
  (BBC 6 Minute English + ChatGPT Voice Mode + REPORT). Attiva questa skill ogni volta
  che l'utente incolla la trascrizione di una nuova conversazione con il relativo REPORT.
---

# Log Speaking Session (English B2/C1 Tracker)

Quando l'utente incolla una nuova trascrizione di speaking (BBC 6 Minute English + ChatGPT Voice Mode) con il relativo `REPORT` finale, esegui questi 4 passaggi in ordine:

## 1. Salva la sessione in `sessions/`
- Crea il file `sessions/YYYY-MM-DD_<argomento-kebab-case>.md` (usando la data corrente dai metadati).
- Includi:
  - Intestazione con: `Prompt version`, `Stima ChatGPT`, e `Stima realistica` (da esaminatore Cambridge severo, senza gonfiare i voti).
  - `## Transcript`: la trascrizione completa e pulita della conversazione (`**ChatGPT:**` / `**User:**`).
  - `## Report ChatGPT`: valutazione CEFR, tabella errori, calchi italiani e flashcard Anki generate da ChatGPT.
  - `## Analisi Esaminatore (Progresso rispetto alle sessioni precedenti)`:
    - Confronto diretto con le ultime 2–3 sessioni in `sessions/` (cosa è migliorato e cosa resta fermo).
    - Focus esplicito su: **1) accordi soggetto-verbo / `-s` / ausiliari**, **2) preposizioni & verb patterns**, **3) calchi dall'italiano** e **4) pulizia della struttura (riavvii a metà frase)**.

## 2. Aggiorna `README.md`
- Leggi `README.md` e aggiungi una nuova riga in fondo alla tabella `## Storico Progressi` con:
  `| YYYY-MM-DD | <Titolo episodio> | <Stima ChatGPT> | <Stima Realistica> | <3-5 errori principali> | [<filename>](sessions/<filename>) |`

## 3. Valuta se aggiornare `prompts/prompt-v6.md`
- Leggi `prompts/prompt-v6.md` (sezione `My top 3 recurring mistakes`).
- Aggiorna i Top 3 **solo se** i pattern ricorrenti sono cambiati in modo significativo rispetto alle ultime sessioni; altrimenti lascialo invariato.

## 4. Commit e Push su GitHub
- Esegui:
  `git add README.md sessions/<filename> [prompts/prompt-v6.md se modificato]`
  `git commit -m "Add session YYYY-MM-DD: <Titolo> (<Stima>)"`
  `git push`

## 5. Risposta finale all'utente
- Rispondi in italiano in modo conciso e pratico:
  - Conferma i file creati/aggiornati (con link cliccabili `file://`) e l'esito del `git push`.
  - Riassumi la **stima realistica Cambridge**, **cosa è migliorato** rispetto alle sessioni precedenti e i **3–4 errori concreti** su cui puntare nella prossima sessione.
  - **Filtro Lessico (max 1–2 espressioni ad alta utilità):** estrai solo 1–2 parole o *phrasal verbs* davvero riutilizzabili in tanti contesti diversi (es. `wear off`), ignorando il lessico di nicchia del tema e le frasi troppo da C1 di ChatGPT. Aggiungi 1 breve nota sul perché vale la pena salvarla.
  - **Flashcard Anki essenziali:** genera solo flashcard mirate per i `[CALCO ITALIANO]`, gli errori ricorrenti e le 1–2 espressioni filtrate (Front: frase italiana pensata; Back: inglese B2 semplice e naturale + nota breve).
