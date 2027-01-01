---
title: "Export, import e backup"
permalink: /guida/export-import-backup/
---

# Export, import e backup

| Ti serve | Usa |
|---|---|
| Cambiare telefono o mettere al sicuro i dati | backup cifrato `.enc` |
| Aprire i movimenti in un foglio di calcolo | CSV |
| Stampare o leggere lo storico | PDF |
| Il riepilogo dell'anno | [bilancio annuo `.ods`](report-e-calendario.md) |

Trovi tutto in **Impostazioni**, tranne il bilancio annuo che è nel Report. CSV, PDF e `.ods` **non sono cifrati**: scegli con cura dove salvarli. L'app te lo ricorda prima di ogni esportazione.

Per creare questi file, l'app ne tiene una copia temporanea nella propria memoria. La cancella al primo riavvio completo o con **Pulisci tutto**.

## Backup cifrato

### Imposta la passphrase

Nella card **Backup cifrato (.enc)** tocca **Imposta** e scegli una passphrase di almeno 12 caratteri. Resta salvata sul telefono, ma **annotala anche altrove**: senza, il file non si apre su un altro telefono. Se la cambi, i file precedenti si aprono solo con quella vecchia.

### Crea un backup

Tocca **Crea .enc** e salva il file fuori dal telefono, per esempio su Drive.

Puoi attivare anche il **backup periodico**: quando apri l'app e sono passate 24 ore dall'ultima, Gyna salva una copia al suo interno. Tiene le ultime 7 e cancella da sola le più vecchie. Sono comode per tornare indietro, ma spariscono se disinstalli: ogni tanto condividi una copia all'esterno.

### Ripristina

- **Ripristina .enc**: scegli il file e, se serve, scrivi la passphrase.
- **Ripristina una copia interna**: scegli tra le copie salvate dall'app, dalla più recente.

Se sul telefono ci sono già dei dati, scegli tu: **Aggiungi** li tiene e salta i doppioni, **Sostituisci tutto** li cancella dopo averne salvato una copia interna.

Il backup contiene movimenti, categorie, conti, prestiti, spese periodiche, voci previste e preferenze principali. Non contiene il blocco dell'app, il PIN di recupero e i consensi.

## Prima di cambiare telefono

Gli aggiornamenti dallo store conservano i dati. Li perdi invece se:

- disinstalli l'app, comprese le copie interne;
- passi a un nuovo telefono senza un backup: né Google né il trasferimento tra telefoni portano con sé i dati di Gyna.

In questi casi crea prima un `.enc` e salvalo altrove.

La Home ti ricorda di fare un backup dopo un certo numero di movimenti. Puoi cambiare la frequenza in **Promemoria backup**. Conta solo il backup cifrato, perché CSV, PDF e `.ods` non bastano a ripristinare tutto.

## Esporta in CSV

Tocca **Esporta CSV** e scegli dove salvare il file. Contiene movimenti, spese periodiche, saldi, prestiti e prelievi. Le voci previste sono solo nel backup `.enc`.

Il file usa `;` come separatore e il punto per i decimali.

## Importa da CSV

1. Tocca **Import CSV** e scegli il file.
2. Controlla l'anteprima.
3. Scegli come procedere:
   - **Aggiungi**: unisce i dati a quelli presenti. Reimportare un file esportato da Gyna non crea doppioni.
   - **Sostituisci tutto**: cancella i dati attuali e li sostituisce. Prima l'app salva una copia cifrata interna; se non ci riesce, non cancella nulla.

Le categorie sconosciute vengono segnalate nell'anteprima.

## Ricomincia da zero

**Pulisci tutto** cancella movimenti, conti, prestiti, spese periodiche, voci previste e categorie personalizzate. Prima salva una copia, che puoi rimettere con **Rimetti i dati di prima**. Impostazioni e passphrase restano.
