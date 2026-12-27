# splunk-siem-home-lab

## Descrizione

Questa repository raccoglie il mio laboratorio domestico con Splunk, costruito per capire come funziona la raccolta e l'analisi dei log in un SIEM.

L'obiettivo è esercitarmi nel lavoro di base di un analista SOC: verificare che gli eventi arrivino correttamente, cercarli e interpretarli, distinguere un segnale interessante dal rumore e trasformare una ricerca in un alert quando ha senso farlo.

## Come è fatto il laboratorio

Il laboratorio usa macchine virtuali separate e una rete isolata.

Una macchina Windows genera gli eventi di sicurezza. Su di essa sono installati Sysmon, che fornisce informazioni dettagliate sui processi, e Splunk Universal Forwarder, che raccoglie i log e li invia al SIEM.

Una macchina Ubuntu ospita Splunk Enterprise, che riceve gli eventi, li indicizza e permette di cercarli e creare alert.

I canali raccolti comprendono i principali log Windows e il canale operativo di Sysmon. In questo modo posso confrontare eventi di autenticazione, eventi di sistema e telemetria sui processi all'interno della stessa piattaforma.

## Come sono organizzati i laboratori

La cartella dedicata al setup raccoglie la configurazione iniziale e la verifica della pipeline di raccolta, compresi i problemi incontrati e il modo in cui sono stati risolti.

Le cartelle dei laboratori sono numerate in ordine di svolgimento. Dentro ciascuna si trovano il report del lavoro svolto e, quando presenti, transcript e screenshot usati come evidenza dei comandi eseguiti, delle ricerche effettuate e dei risultati ottenuti.

Ogni laboratorio parte da una domanda precisa: prima genero o raccolgo gli eventi, poi li cerco in Splunk, confronto il risultato con i log locali e valuto se il segnale è sufficiente per costruire una detection.

## Cosa viene esercitato

Nei laboratori lavoro soprattutto su:

- verifica della raccolta dei log e diagnosi dei problemi di invio;
- ricerche in Splunk con il linguaggio SPL;
- eventi di accesso Windows, in particolare gli accessi falliti;
- telemetria Sysmon sui processi e sulle righe di comando;
- soglie e finestre temporali per riconoscere attività ripetute;
- creazione e validazione di alert pianificati;
- limiti delle detection, falsi positivi e possibili miglioramenti.

Un esempio è il riconoscimento di numerosi accessi falliti in pochi minuti, possibile segnale di brute force. Un altro è l'individuazione di PowerShell avviato con comandi codificati, una tecnica che può essere usata per rendere meno leggibile ciò che viene eseguito.

## Note

Si tratta di un laboratorio controllato, non di un SOC di produzione. Gli eventi sono generati in macchine virtuali isolate e le detection sono volutamente semplici: servono a capire il percorso completo, dalla generazione del log all'alert, e a riconoscere i limiti di una regola prima di renderla più complessa.
