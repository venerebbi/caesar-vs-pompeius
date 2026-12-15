# CAESAR vs POMPEIUS — La guerra civile (49–45 a.C.)

App didattica **offline** per la classe 2ª della scuola secondaria di secondo grado (indirizzo CAT / “geometra”).
Un unico file: `index.html`. Nessuna installazione, nessuna libreria, nessuna connessione a internet.

## Come si usa

1. Copia `index.html` sul PC (chiavetta, LIM, laboratorio).
2. Doppio clic: si apre nel browser (consigliati Chrome o Edge aggiornati).
3. Scegli la lingua, scrivi il nome (facoltativo: comparirà sul quaderno) e premi **Entra nel mondo**.

I progressi vengono salvati solo in locale nel browser (`localStorage`, chiave `cvp.v1`).
Nessun dato viene inviato altrove. Per azzerare tutto: **Impostazioni → Azzera i progressi**.

## Contenuti

| Sezione | Cosa contiene |
|---|---|
| **5 mondi giocabili** | Roma · Curia del Senato (49 a.C.) → Il Rubicone (10 gen. 49 a.C.) → Accampamento e cantiere (Ilerda, Durazzo) → Farsalo (9 ago. 48 a.C.) → Alessandria d’Egitto (48–47 a.C.) |
| **10 personaggi giocabili** | Cesare, Pompeo, Tito, Quinto, Boduorix, Catone, Lentulo Crure, Cleopatra VII, Tolomeo XIII, Aula (ogni card ha ruolo, statistiche, mosse, descrizione) |
| **9 schede storiche (NPC)** | Cicerone, Catilina, Crasso, Vercingetorige, Bruto, Cassio, Ottaviano, Antonio, Giuba I — si sbloccano parlando con i personaggi nei mondi |
| **6 laboratori** | 4 STA: **castrum**, **ponte su pali**, **via munita**, **scorpione**; 2 battaglie: **Farsalo**, **assedio di Alessandria** |
| **Prologo ed epilogo** | Prologo in 5 tappe (70 → 50 a.C.); epilogo in 3 tappe (44 → 43 → 31 a.C.) |
| **Linea del tempo** | 21 tappe dal 70 a.C. al 31 a.C., con vista ridotta a 7 tappe (schema del libro) |
| **Glossario** | 60 voci in 5 lingue, con ricerca, categorie e lettura ad alta voce |
| **Quaderno** | Card raccolte, timeline, 4 mappe “Uno sguardo d’insieme”, tavola del castrum, card di educazione civica **Passato/Presente: il cesarismo** con domanda finale. Stampa A4 ed esportazione in `.txt` |
| **Esercizi** | Ogni mondo chiude con 3 domande a scelta multipla (con spiegazione) e 1 esercizio vero/falso nello stile del libro |

Riferimenti al libro in adozione: capitolo 20, **pp. 342–351** (le pagine sono indicate in ogni mondo, card e tappa).

## Comandi nel mondo

- **Muoversi**: frecce direzionali, tasto WASD, D-pad a schermo oppure clic su un oggetto (il personaggio ci va da solo). Le frecce seguono le direzioni dello schermo (su = su, destra = destra…): il personaggio sale e scende dalle piattaforme rialzate (es. il podio del decreto a Roma) e non attraversa muri, colonne, alberi né acqua.
- **Agire**: Invio oppure il pulsante che compare in basso a destra quando si è vicini a un oggetto.
- **Leggi**: ascolta il testo; **Indizio**: suggerimento.
- Nessun timer, nessun punteggio negativo: si può riprovare quanto si vuole.

## Lingue e accessibilità

- **Interfaccia e glossario**: italiano, English, العربية (RTL), 中文, বাংলা. I testi storici sono in italiano e inglese.
- **🔊 Audio**: lettura ad alta voce con la sintesi vocale del sistema (la qualità dipende dalle voci installate sul PC). Prima di leggere, l'app trasforma date e numeri in lettere (“49 a.C.” → “quarantanove avanti Cristo”), così il sintetizzatore non può confonderli con anni recenti.
- **Aa**: tre dimensioni del testo.
- **◐**: alto contrasto.
- **🐢**: riduce le animazioni.
- Font alternativo per dislessia, testi brevi, icone sempre accompagnate dalla parola.

## Per il docente

- **Revisione traduzioni** (in Impostazioni): tabella con tutte le chiavi dell’interfaccia nelle 5 lingue, utile per controlli o correzioni.
- La card **Passato/Presente: il cesarismo** (p. 348) unisce storia ed educazione civica: concetto, domanda a scelta multipla con spiegazione e spunto di discussione.
- Il **Quaderno** è stampabile su A4 (le barre e i pulsanti vengono nascosti in stampa): utile come prodotto interdisciplinare Storia + STA (tavola del castrum).

## Note tecniche

- Un solo file `index.html`: HTML + CSS + JavaScript, grafica vettoriale (SVG inline e Canvas 2D), stemma della scuola incorporato.
- Nessuna richiesta di rete: nessun font, immagine o script esterno.
- Le date sono tutte **avanti Cristo (a.C.)**: il 49 a.C. è il 705º anno di Roma, non il 1949.
- Testato con Chrome/Edge su Windows; funziona anche da chiavetta USB.

## Crediti

I.I.S. “Leonardo da Vinci” · Poggiomarino (NA) · cod. NAIS019006 — attività didattica offline.
