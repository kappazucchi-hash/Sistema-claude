# SYSTEM — Guida semplice

## Installare su Android (gratis)
**Modo A, più semplice (funziona subito, senza installazione):** copia la cartella SYSTEM sul telefono, apri `index.html` con Chrome. I dati restano salvati nel browser. Non è installabile e le notifiche non funzionano.

**Modo B, installabile come app (PWA):** serve un indirizzo https gratuito.
1. Crea un account gratuito su GitHub (github.com) oppure Netlify (netlify.com).
2. GitHub Pages: nuovo repository pubblico, carica tutti i file della cartella SYSTEM, poi Settings > Pages > "Deploy from a branch" (main). Netlify: trascina la cartella su "Netlify Drop".
3. Apri l'indirizzo ottenuto con Chrome sul telefono, menu ⋮ > "Installa app" (o "Aggiungi a schermata Home").
Il repository è pubblico ma i tuoi dati NON ci finiscono: restano nel telefono. Non scrivere mai la chiave Gemini nei file.

**APK:** non è stato prodotto (qui non è possibile compilarlo). La PWA installata si comporta come un'app e non costa nulla.

## Backup (importante)
Impostazioni e backup > "Esporta backup JSON" ogni settimana. Se cancelli i dati di Chrome perdi l'archivio. "Ripristina" reimporta il file. Il backup non contiene la chiave Gemini.

## Gemini gratis (facoltativo)
1. Vai su aistudio.google.com con il tuo account Google > "Get API key".
2. Nell'app: Il Sistema AI > incolla la chiave. Va reinserita a ogni apertura (non viene salvata, per sicurezza).
3. Modello predefinito: `gemini-3.5-flash-lite`, indicato da Google per i nuovi progetti. Se non risponde, cambialo in Impostazioni (es. `gemini-3.6-flash`). Disponibilità e limiti gratuiti dipendono dal tuo account Google: verificali in AI Studio.
Sicurezza: in un'app senza server la chiave è esposta a chi usa il tuo telefono o ispeziona la pagina. Usa una chiave dedicata senza fatturazione e non condividerla. Le finanze non vengono mai inviate.

## Cosa NON può funzionare senza servizi esterni
- AI e risposte di Gemini: servono internet e la chiave.
- Notifiche affidabili a app chiusa: richiedono un server push; qui arrivano solo se l'app è aperta o da poco in background.
- Blocco biometrico: non disponibile in una PWA, non è simulato.
- Sincronizzazione tra dispositivi: assente (usa il backup).
- Voce: dettato e lettura usano il browser; la qualità dipende da Android.

## Fumo
L'app è un supporto, non una terapia. Per un percorso di smettere parla con medico, farmacista o centro antifumo (Telefono Verde contro il Fumo ISS: 800 554088, verifica il numero).
