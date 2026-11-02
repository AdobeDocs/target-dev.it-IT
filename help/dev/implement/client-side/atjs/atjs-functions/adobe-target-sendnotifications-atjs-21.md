---
keywords: adobe.target.sendNotifications, sendNotifications, sendnotifications, invia notifiche, notifiche, at.js, funzioni, funzione, 9 $
description: Utilizza [!UICONTROL adobe.target.sendNotifications()] per at.js per inviare notifiche al server Edge [!DNL Target] quando viene eseguito il rendering di un'esperienza che non utilizza [!UICONTROL applyOffer]. (at.js.2.1 +)
title: Come si utilizza la funzione adobe.target.sendNotifications()?
feature: at.js
exl-id: 1a08da10-31a0-4b0b-af7d-91ed7d32c308
TQID: https://experienceleague.adobe.com/QprkTK-0WGq-fzJ9e3FUSAZAandaZFiUY62-zQ6ajY8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: a1af9d2c909d9b3d506dd4875d1bd75149dbf636
workflow-type: tm+mt
source-wordcount: '643'
ht-degree: 83%
---
# [!UICONTROL adobe.target.sendNotifications(options)]

Questa funzione invia una notifica al server Edge [!DNL Target] quando viene eseguito il rendering di un&#39;esperienza senza utilizzare `[!UICONTROL adobe.target.applyOffer()]` o `[!UICONTROL adobe.target.applyOffers()]`.

>[!NOTE]
>
>Questa funzione è stata introdotta in at.js 2.1.0 e sarà disponibile per tutte le versioni successive alla versione 2.1.0.

| Chiave | Tipo | Obbligatorio | Descrizione |
| --- | --- | --- | --- |
| consumerId | Stringa | No | Il valore predefinito è la mbox globale del client, se non specificato. Questa chiave si utilizza per generare l’ID dati supplementare utilizzato per l’integrazione A4T. |
| Richiesta | Oggetto | Sì | Vedi la tabella Richieste di seguito. |
| timeout | Numero | No | Timeout richiesta. Se non specificato, si utilizza il timeout predefinito di at.js. |

## Richiesta

| Nome campo | Tipo | Obbligatorio | Limitazione | Descrizione |
| --- | --- | --- | --- | --- |
| Request > notifications | Array di oggetti | Sì |  | Notifiche per il contenuto visualizzato, i selettori su cui è stato fatto clic e/o le visualizzazioni o le mbox visitate. |
| Request > notifications > address | Oggetto | No |  |  |
| Request > notifications > address > url | Stringa | No |  | URL da cui è stata avviata la notifica. |
| Request > notifications > address > referringUrl | Stringa | No |  | URL di riferimento da cui è stata avviata la notifica. |
| Request > notifications > parameters | Stringa | No | I seguenti nomi non sono consentiti per i parametri:<ul><li>orderId</li><li>orderTotal</li><li>productPurchasedIds</li></ul>Considera i seguenti aspetti:<ul><li>Limite massimo di parametri: 50.</li><li>Il nome del parametro non può restare vuoto.</li><li>Lunghezza massima del nome del parametro: 128.</li><li>Il nome del parametro non può iniziare con “profile”.</li><li>Lunghezza massima del valore parametro: 5000.</li></ul> |  |
| Request > notifications > profileParameters | Stringa | No | I seguenti nomi non sono consentiti per i parametri:<ul><li>orderId</li><li>orderTotal</li><li>productPurchasedIds</li></ul>Considera i seguenti aspetti:<ul><li>Limite massimo di parametri: 50.</li><li>Il nome del parametro non può restare vuoto.</li><li>Lunghezza massima del nome del parametro: 128.</li><li>Il nome del parametro non può iniziare con “profile”.</li><li>Lunghezza massima del valore parametro: 5000.</li></ul> |  |
| Request > notifications > order | Oggetto | No |  | Oggetto che descrive i dettagli dell’ordine. |
| Request > notifications > order > id | Stringa | No | `<=` 250 caratteri. | ID ordine. |
| Request > notifications > order > total | Stringa | No | `>=` 0 | Totale ordine. |
| Request > notifications > order > purchasedProductIds | Array di stringa | No | <ul><li>Non sono consentiti valori vuoti.</li><li>Lunghezza massima di ogni ID prodotto: 50.</li><li>Lunghezza massima degli ID dei prodotti, separati da virgole e concatenati: 250.</li></ul> | ID dei prodotti di un ordine. |
| Request > notifications > product | Oggetto | No |  |  |
| Request > notifications > product > id | Stringa | No | `<=` 128 caratteri; non può essere vuoto. | ID prodotto. |
| Request > notifications > product > categoryId | Stringa | No | `<=` 128 caratteri; non può essere vuoto. | ID categoria. |
| Request > notifications > id | Stringa | Sì | `<=` 200 caratteri. | L’ID della notifica viene restituito nella risposta e indica che la notifica è stata elaborata correttamente. |
| Request > notifications > impressionId | Stringa | No | `<= 128` caratteri. | L’ID dell’impression viene utilizzato per unire (collegare) la notifica corrente con una notifica precedente o per eseguire una richiesta. Se entrambi corrispondono, la seconda e altre richieste successive non genereranno una nuova impression per l’attività o l’esperienza. |
| Request > notifications > type | Stringa | Sì | è supportato il tipo &quot;click&quot; o &quot;display&quot;. | Tipo di notifica. |
| Request > notifications > timestamp | Numero`<int64>` | Sì |  | Marca temporale della notifica, in millisecondi trascorsi dall’epoca UNIX. |
| Request > notifications > tokens | Array di stringa | Sì |  | Elenco di token per i contenuti visualizzati o i selettori su cui è stato fatto clic, in base al tipo di notifica. |
| Request > notifications > mbox | Oggetto | No |  | Notifiche per la mbox. |
| Request > notifications > mbox > name | Stringa | No | Non sono consentiti valori vuoti.<p>Caratteri consentiti: vedi la nota in calce alla tabella. | Nome Mbox. |
| Request > notifications > mbox > state | Stringa | No |  | Token dello stato della mbox. |
| Request > notifications > view | Oggetto | No |  |  |
| Request > notifications > view > id | Intero `<int64>` | No |  | ID visualizzazione. ID assegnato alla visualizzazione al momento della creazione della stessa tramite l’API per le visualizzazioni. |
| Request > notifications > view > name | Stringa | No | `<= 128` caratteri. | Nome della visualizzazione. |
| Request > notifications > view > key | Stringa | No | `<=` 512 caratteri. | Chiave visualizzazione. Chiave impostata per la visualizzazione tramite l’API. |
| Request > notifications > view > state | Stringa | No |  | Token dello stato della visualizzazione. |

**Nota**: i seguenti caratteri sono *non* consentiti per `Request > notifications > mbox > name`:

```
- '-, ./=`:;&!@#$%^&*()+|?~[]{}'
```

## Chiamata sendNotifications() dopo il rendering delle mbox preacquisite

```javascript {line-numbers="true"}
function createTokens(options) {
  return options.map(e => e.eventToken);
}

function createNotification(mbox, type, tokens) {
  const id = 11111; // here we should use a random ID like UUID
  const timestamp = Date.now();
  const { name, state, parameters, profileParameters, order, product } = mbox;
  const result = {
    id,
    type,
    timestamp,
    parameters,
    profileParameters,
    order,
    product
  };

  result.mbox = { name, state };
  result.tokens = tokens;

  return result;
}

adobe.target.getOffers({
  request: {
    prefetch: {
      mboxes: [
        {
          index: 0,
          name: "a1-serverside-ab"
        }
      ]
    }
  }
})
.then(response => {
  const mboxes = response.prefetch.mboxes;
  const notifications = mboxes.map(mbox => {
    const type = "display";
    const tokens = createTokens(mbox.options);

    return createNotification(mbox, type, tokens);
  });
  
  adobe.target.sendNotifications({
    request: { notifications }
  });
})
```

>[!NOTE]
>
>Se utilizzi [!DNL Adobe Analytics], `[!UICONTROL getOffers()]` solo con preacquisizione e `[!UICONTROL sendNotifications()]`, la richiesta di [!DNL Analytics] deve essere attivata dopo l&#39;esecuzione di `[!UICONTROL sendNotifications()]`. Lo scopo di questo controllo è garantire che l&#39;identificatore SDID generato da `[!UICONTROL sendNotifications()]` corrisponda all&#39;identificatore SDID inviato a [!DNL Analytics] e [!DNL Target].



