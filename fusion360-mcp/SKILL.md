---
name: fusion360-mcp
description: "Metodo per modellare in Fusion 360 con il connettore ufficiale Autodesk Fusion: unità, piani e coordinate, componenti, conferme prima di unire, verifiche e regole per la stampa 3D (Bambu Lab)."
---

# Modellare in Fusion 360 con il connettore Autodesk

Questa skill dà il **metodo**. I comandi veri li fornisce il connettore ufficiale **Autodesk Fusion** (Fusion MCP Server, attivo in Fusion: Preferenze → Generale → API).

- Usa **solo gli strumenti che il connettore espone in questa sessione**. Leggine nomi e descrizioni prima di iniziare e non inventare comandi.
- Se il connettore non risponde, chiedi all'utente di aprire Fusion e di controllare che "Fusion MCP Server" sia attivo.

## 0. Prima di toccare il modello

1. Interroga lo stato del progetto: documento aperto, corpi, componenti, timeline.
2. Non dare per scontato che il lavoro di una sessione precedente ci sia ancora: Fusion può essersi chiuso, l'utente può aver annullato o modificato a mano.
3. Se qualcosa non torna, chiedi all'utente prima di procedere.

## 1. Dati di partenza

L'utente parte spesso da **foto, proiezioni ortogonali (vista frontale, laterale, dall'alto) e misure**.

- Elenca le misure che userai e da quale vista arrivano. Segnala quelle stimate o ricavate in scala da un'immagine.
- Se una misura indispensabile manca o le viste si contraddicono, chiedila. Non inventarla.
- Fissa all'inizio l'**origine** (per esempio il centro della base o l'asse di simmetria) e l'orientamento: X = larghezza, Y = profondità, Z = altezza.

## 2. Unità di misura

- L'API di Fusion lavora internamente in **centimetri**. Se uno strumento accetta numeri senza unità, considerali centimetri: **5 mm = 0,5**.
- Se lo strumento accetta valori con l'unità (per esempio "5 mm"), scrivi sempre l'unità.
- Dopo la prima estrusione **misura** il corpo e controlla che le dimensioni siano quelle attese.
- Campanelli d'allarme: un valore sopra 50 è mezzo metro, sopra 100 è quasi certamente una confusione tra mm e cm.

## 3. Piani e direzioni

| Piano | Per cosa | L'estrusione va lungo |
|---|---|---|
| XY | basi, piastre, piante | Z (positivo = in su) |
| XZ | profilo frontale | Y |
| YZ | profilo laterale | X |

- Sui piani verticali (XZ e YZ) le coordinate dello schizzo **possono risultare invertite** rispetto alla Z del mondo, perché in Fusion lo schizzo su XZ ha la Y rivolta verso -Z. Al primo schizzo su un piano verticale, **verifica con una misura** dove è finito il profilo e correggi il segno.
- Prima di ogni estrusione chiediti dove deve finire il materiale, su quale piano sta lo schizzo e se serve una distanza positiva o negativa.
- Per lavorare a un'altra quota usa un piano sfalsato (offset) invece di spostare lo schizzo a mano.

## 4. Ordine di lavoro

1. Volume principale (estrusione o rivoluzione)
2. Svuotamenti e tasche
3. Fori e intagli
4. Raccordi e smussi, **per ultimi**

Dopo ogni operazione che cambia la geometria, gli indici di facce e spigoli **cambiano**. Interroga di nuovo il corpo e individua facce e spigoli dalla **geometria** (posizione, area, lunghezza), non da un numero ricordato.

## 5. Pezzi separati e unione

- Crea ogni parte come **corpo o componente separato**, con un nome chiaro.
- Progetta ogni parte centrata sull'origine, poi spostala nella posizione finale e verifica le **interferenze**.
- **Non unire, sottrarre o intersecare mai i corpi senza conferma dell'utente.** Prima elenca i corpi, descrivi cosa unirai a cosa e aspetta il sì. Unire è difficile da disfare.
- Se il connettore non permette un'operazione booleana, prepara i corpi "utensile" e indica all'utente cosa fare a mano: Modifica → Combina, con corpo di destinazione, corpi utensile, operazione e "Mantieni utensili".

## 6. Regole per la stampa 3D (FDM, Bambu Lab)

| Elemento | Minimo | Consigliato |
|---|---|---|
| Spessore parete | 0,8 mm | 1,2 mm o più |
| Foro | misura + 0,2 mm | misura + 0,4 mm |
| Gioco tra parti che si incastrano | 0,2 mm | 0,3 mm |
| Sbalzo senza supporti | 45° | 35° |
| Dettaglio in rilievo o testo | 0,6 mm di larghezza | 1 mm |

- Pensa a **come appoggerà sul piatto**: una faccia piana grande in basso, gli sbalzi ridotti al minimo.
- I pezzi grandi o con livree a più colori conviene dividerli in parti separate, da esportare in **3MF** per Bambu Studio.

## 7. Verifiche finali

- Misura ogni corpo: ingombro e volume coerenti con le misure di partenza.
- Controlla le interferenze tra componenti.
- Inquadra tutto e, se il connettore lo permette, guarda il risultato.
- Riassumi all'utente: corpi creati, misure finali, cosa resta da fare a mano.

## 8. Salvare e esportare

- **Esportare non salva il progetto.** Se il connettore non ha un comando di salvataggio, chiedi all'utente di salvare con **Ctrl+S** e aspetta la conferma.
- Esporta solo dopo il salvataggio: **3MF** per Bambu Studio, STL se richiesto, STEP per scambiare il modello con altri CAD.
