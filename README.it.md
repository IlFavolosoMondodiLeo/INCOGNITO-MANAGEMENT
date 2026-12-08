[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

# INCOGNITO MANAGEMENT

**Gestisci la modalità di navigazione in incognito di Google Chrome attraverso il Registro di sistema e script Batch.**

INCOGNITO MANAGEMENT è un'utility per Windows progettata per controllare la disponibilità della modalità di navigazione in incognito di Google Chrome.

Consente di scegliere fra tre configurazioni:

- Abilitare la navigazione in incognito.
- Disabilitare la navigazione in incognito.
- Forzare la navigazione in incognito.

Il progetto comprende uno script Batch, file del Registro di sistema e istruzioni per l'utilizzo del Prompt dei comandi.

## Funzionalità

- Abilitazione e disabilitazione della modalità in incognito.
- Forzatura dell'avvio di Chrome in modalità incognito.
- Gestione delle policy di Chrome attraverso il Registro di sistema.
- Creazione automatica di backup della chiave di registro di Chrome.
- Rimozione di eventuali valori di registro in conflitto o obsoleti.
- Riavvio di Google Chrome dopo l'applicazione della configurazione scelta.
- Possibilità di utilizzare metodi alternativi attraverso file `.REG` e comandi da Prompt dei comandi.

## Requisiti

- Microsoft Windows.
- Google Chrome installato.
- Privilegi di amministratore.
- Accesso al Registro di sistema di Windows.

## Come viene gestita la modalità in incognito

Google Chrome utilizza la seguente chiave del Registro di sistema:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome
```

Il valore consigliato è:

```text
IncognitoModeAvailability
```

Si tratta di un valore DWORD (32 bit) che può assumere tre configurazioni:

| Valore DWORD | Comportamento |
|---:|---|
| `0` | Navigazione in incognito abilitata |
| `1` | Navigazione in incognito disabilitata |
| `2` | Navigazione in incognito forzata |

### Valore alternativo del Registro di sistema

L'articolo descrive anche il precedente valore `IncognitoEnabled`:

| Valore di registro | Dato | Comportamento |
|---|---:|---|
| `IncognitoEnabled` | `0` | Disabilitata |
| `IncognitoEnabled` | `1` | Abilitata |

`IncognitoEnabled` è deprecato. Per le configurazioni attuali è preferibile utilizzare `IncognitoModeAvailability`.

**Importante:** non configurare contemporaneamente entrambi i valori del Registro di sistema, perché potrebbero generare comportamenti in conflitto.

## Comandi da Prompt dei comandi

È possibile modificare direttamente la configurazione utilizzando un Prompt dei comandi avviato con privilegi amministrativi.

### Abilitare la navigazione in incognito

```bat
REG ADD HKLM\SOFTWARE\Policies\Google\Chrome /v IncognitoModeAvailability /t REG_DWORD /d 0 /f
```

### Disabilitare la navigazione in incognito

```bat
REG ADD HKLM\SOFTWARE\Policies\Google\Chrome /v IncognitoModeAvailability /t REG_DWORD /d 1 /f
```

### Forzare la navigazione in incognito

```bat
REG ADD HKLM\SOFTWARE\Policies\Google\Chrome /v IncognitoModeAvailability /t REG_DWORD /d 2 /f
```

Per applicare le modifiche è necessario riavviare Google Chrome.

## Script Batch

Il progetto comprende uno script Batch denominato:

```text
IncognitoModeAvailability.bat
```

Lo script mette a disposizione un'interfaccia interattiva che consente di selezionare la configurazione desiderata.

### Opzioni disponibili

| Opzione | Azione |
|---|---|
| `YES` | Abilita la navigazione in incognito |
| `NO` | Disabilita la navigazione in incognito |
| `FORCED` | Forza la navigazione in incognito |

Utilizza il tasto `TAB` per selezionare una delle opzioni e premi `INVIO` per confermare.

### Processo di esecuzione

Lo script Batch esegue le seguenti operazioni:

1. Verifica che sia stato avviato con privilegi di amministratore.
2. Crea le directory di lavoro necessarie.
3. Mostra le opzioni di configurazione disponibili.
4. Chiude Google Chrome prima di modificare la configurazione.
5. Crea un backup della chiave di registro di Chrome, se disponibile.
6. Rimuove eventuali valori di registro relativi alla modalità incognito in conflitto.
7. Applica la configurazione `IncognitoModeAvailability` selezionata.
8. Avvia nuovamente Google Chrome.
9. Elimina i file temporanei utilizzati durante l'esecuzione.

I backup del Registro di sistema vengono salvati nella directory `BACKUP`. Ogni file contiene un riferimento temporale nel nome.

Esempio:

```text
BACKUP\
    Google Chrome (20250426183305).reg
```

## File del Registro di sistema

Il progetto mette a disposizione anche configurazioni alternative sotto forma di file `.REG`.

Questi file consentono di modificare la modalità in incognito senza eseguire lo script Batch.

### Abilitare la navigazione in incognito

Nome suggerito: `IncognitoModeAvailability (YES).reg`

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome]

"IncognitoModeAvailability"=dword:00000000
```

### Disabilitare la navigazione in incognito

Nome suggerito: `IncognitoModeAvailability (NO).reg`

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome]

"IncognitoModeAvailability"=dword:00000001
```

### Forzare la navigazione in incognito

Nome suggerito: `IncognitoModeAvailability (FORCED).reg`

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome]

"IncognitoModeAvailability"=dword:00000002
```

Per applicare una configurazione, salva il contenuto desiderato con estensione `.reg` e fai doppio click sul file ottenuto.

## Forzare la navigazione in incognito con un collegamento

Google Chrome supporta anche il parametro da riga di comando `--incognito`.

È possibile creare un collegamento di Windows utilizzando la seguente destinazione:

```text
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --incognito
```

Questo comando avvia Chrome in modalità incognito senza modificare permanentemente il Registro di sistema.

È una soluzione utile quando desideri avviare in modalità incognito uno specifico collegamento a Chrome.

## Abilitare le estensioni nella modalità in incognito

Per impostazione predefinita, le estensioni di Chrome sono disabilitate durante la navigazione in incognito.

Per abilitare un'estensione:

1. Apri Google Chrome.
2. Accedi a **Estensioni → Gestisci estensioni**.
3. Individua l'estensione che desideri utilizzare.
4. Apri i relativi dettagli.
5. Abilita l'opzione **Consenti modalità di navigazione in incognito**.

Ripeti la procedura per ogni estensione che desideri rendere disponibile.

## Download del progetto

Scarica direttamente da GitHub l'ultima versione disponibile:

[Scarica INCOGNITO MANAGEMENT](https://github.com/USERNAME/REPOSITORY/releases/latest)

## Informazioni sul progetto

| Proprietà | Valore |
|---|---|
| Progetto | INCOGNITO MANAGEMENT |
| Versione | 1.0 |
| Lingua | Inglese |
| Piattaforma | Microsoft Windows |
| Licenza | CC BY-NC-SA 4.0 |
| Dimensione archivio originale | 7.034 byte |
| MD5 archivio originale | `06fc4df48d54790bd8b4ebff02b0e990` |

## Articolo originale

[Come gestire la navigazione in incognito di Google Chrome — Il Favoloso Mondo di Leo](https://ilfavolosomondodileo.wordpress.com/2025/04/27/come-gestire-la-navigazione-in-incognito-di-google-chrome/)

---

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)
