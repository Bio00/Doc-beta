# Doc — beta

App per Mac per i soci di **Doc Servizi**: calendario, conteggi, nota riepilogativa, pezze giustificative, fatture e altro, sopra il sito soci.docservizi.net. Progetto personale, **non ufficiale**.

## Requisiti
- macOS 26 (Tahoe) o successivo
- Mac con chip Apple **o** Intel (dalla versione 0.9.1). Sui Mac Intel serve comunque macOS 26: va bene solo per i modelli che lo supportano.

## Installazione
1. Scarica **Doc.zip** dall'[ultima release](https://github.com/Bio00/Doc-beta/releases/latest) e aprilo: compare **Doc.app**.
2. Trascina **Doc.app** nella cartella **Applicazioni**.
3. Al primo avvio macOS dice che l'app non è verificata (non è firmata da Apple). Apri **Impostazioni di Sistema → Privacy e sicurezza**, scorri in fondo e premi **Apri comunque** accanto a "Doc". In alternativa, nel Terminale:
   ```
   xattr -dr com.apple.quarantine /Applications/Doc.app
   ```
4. Accedi con le **tue** credenziali del sito soci: restano solo sul tuo Mac e vanno solo al sito di Doc Servizi.

Gli aggiornamenti arrivano da soli: l'app li controlla a ogni avvio (menu **Doc → Controlla aggiornamenti…**).

## Come segnalare problemi
Nella schermata che non va premi **⌘⇧D** (menu Debug → Segnala un problema…) e scrivi cosa non va o cosa cambieresti. Non scrivere dati personali nella nota.

## Log
L'app invia qui, come issue, un log **ripulito**: schermate aperte, operazioni riuscite o fallite, tempi e le note delle segnalazioni. Non contiene dati personali, dati inviati al sito, risposte del sito, importi o password (numeri lunghi, e-mail e parametri vengono cancellati). L'invio automatico si può disattivare dal menu Debug.
