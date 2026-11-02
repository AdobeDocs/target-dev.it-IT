---
keywords: implementazione, libreria javascript, js, atjs, decisioning sul dispositivo, decisioning sul dispositivo, at.js, su dispositivo, sul dispositivo, implementazione0
description: Scopri come eseguire [!UICONTROL le decisioni sul dispositivo] con la libreria at.js
title: Come funziona il decisioning sul dispositivo con la libreria JavaScript at.js?
feature: at.js
exl-id: bd0e062f-c259-46f3-adba-e380af058ac8
TQID: https://experienceleague.adobe.com/5cYQQDwAwUbKanR3Wbt7ckKnGwHvz3arqn0zjdz6SBc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 235baadf4059d2c363368408012630d6619aef99
workflow-type: tm+mt
source-wordcount: '3835'
ht-degree: 4%
---
# [!UICONTROL Decisioning sul dispositivo] per at.js

A partire dalla versione 2.5.0, at.js offre [!UICONTROL decisioning sul dispositivo]. [!UICONTROL Decisioning sul dispositivo] consente di memorizzare nella cache le attività [Test A/B](https://experienceleague.adobe.com/docs/target/using/activities/abtest/test-ab.html?lang=it) e [Targeting esperienza](https://experienceleague.adobe.com/docs/target/using/activities/experience-targeting/experience-target.html?lang=it) (XT) nel browser per eseguire decisioni in memoria senza una richiesta di blocco della rete all&#39;Edge Network [!DNL Adobe Target].

>[!NOTE]
>
>[!UICONTROL Decisioning sul dispositivo] è disponibile sia per le implementazioni lato client che per quelle lato server. Questo articolo descrive [!UICONTROL decisioning sul dispositivo] per il lato client. Per informazioni relative a [!UICONTROL decisioning sul dispositivo] per lato server, consulta la documentazione sull&#39;implementazione lato server [qui](../../../server-side/sdk-guides/on-device-decisioning/overview.md).

[!DNL Target] offre inoltre la flessibilità di fornire l&#39;esperienza più rilevante e aggiornata dalle attività di personalizzazione basate sulla sperimentazione e sull&#39;apprendimento automatico (basate su apprendimento automatico) tramite una chiamata al server live. In altre parole, quando le prestazioni sono più importanti, puoi scegliere di utilizzare [!UICONTROL le decisioni sul dispositivo]. Tuttavia, quando è necessaria l’esperienza più rilevante, aggiornata e basata su apprendimento automatico, è possibile effettuare una chiamata al server.

## Quali sono i vantaggi di [!UICONTROL decisioning sul dispositivo]?

I vantaggi di [!UICONTROL decisioning sul dispositivo] includono:

* **Fornisci esperienze e decisioni rapide e sorprendenti.** Il bucket e il decisioning vengono eseguiti in memoria e sul browser per evitare il blocco delle richieste di rete.
* **Migliora le prestazioni dell&#39;applicazione.** Esegui esperimenti e fornisci personalizzazione ai clienti e agli utenti senza compromettere le esperienze degli utenti finali.
* **Miglioramento del punteggio di qualità del sito Google.** Con le decisioni prese in memoria, migliora il punteggio di qualità del sito Google del tuo business online per renderlo più individuabile dai consumatori.
* **Scopri da analisi in tempo reale.** Ottieni informazioni sulle prestazioni dell&#39;attività in tempo reale tramite il reporting di [Analytics for Target](https://experienceleague.adobe.com/docs/target/using/integrate/a4t/a4t.html?lang=it) (A4T). A4T consente di ruotare la strategia nei momenti critici.

## Funzioni supportate

Il SDK JS [!DNL Adobe Target] offre ai clienti la flessibilità di scegliere tra prestazioni e aggiornamento dei dati per le decisioni. In altre parole, se la distribuzione dei contenuti personalizzati più rilevanti e coinvolgenti tramite l’apprendimento automatico è la cosa più importante per te, è necessario effettuare una chiamata al server live. Tuttavia, quando le prestazioni sono più importanti, è necessario prendere una decisione su dispositivo e in memoria. Per il funzionamento di [!UICONTROL decisioning sul dispositivo], consulta l&#39;elenco delle funzionalità supportate:

* Tipi di attività
* Targeting del pubblico
* Metodo di allocazione

Per ulteriori informazioni, consulta [Funzionalità supportate per [!UICONTROL decisioning sul dispositivo]](/help/dev/implement/client-side/atjs/on-device-decisioning/supported-features.md).

## Come funziona [!UICONTROL decisioning sul dispositivo]?

Quando distribuisci e inizializzi at.js con [!UICONTROL decisioning sul dispositivo] abilitato, un [artefatto della regola](/help/dev/implement/client-side/atjs/on-device-decisioning/rule-artifact.md) che include [!UICONTROL decisioning sul dispositivo] per attività A/B e XT, tipi di pubblico e risorse viene scaricato dalla rete CDN Akamai più vicina al visitatore e memorizzato nella cache locale nel browser del visitatore. Quando si effettua una richiesta da at.js per recuperare un’esperienza, la decisione relativa all’esperienza da restituire viene presa in memoria, in base ai metadati codificati nell’artefatto della regola memorizzata nella cache.

## Metodo di decisione

Con [!UICONTROL decisioning sul dispositivo], [!DNL Target] introduce una nuova impostazione denominata Metodo di decisione. L’impostazione del metodo Decisioning determina il modo in cui at.js distribuisce le esperienze. Il metodo Decisioning ha tre valori:

* Solo lato server
* Solo su dispositivo
* Ibrido

### Solo lato server

Solo lato server è il metodo decisionale predefinito impostato automaticamente quando at.js 2.5.0+ viene implementato e distribuito sulle proprietà web.

Se si utilizza solo lato server come configurazione predefinita, tutte le decisioni vengono prese sulla rete Edge [!DNL Target], il che comporta una chiamata di blocco al server. Questo approccio può introdurre una latenza incrementale, ma offre anche vantaggi significativi, come la possibilità di applicare le funzionalità di machine learning di [!DNL Target], che includono [attività Consigli](https://experienceleague.adobe.com/docs/target/using/recommendations/recommendations.html?lang=it), [Automated Personalization](https://experienceleague.adobe.com/docs/target/using/activities/automated-personalization/automated-personalization.html?lang=it) (AP) e [Targeting automatico](https://experienceleague.adobe.com/docs/target/using/activities/auto-target/auto-target-to-optimize.html?lang=it).

Inoltre, migliorare le tue esperienze personalizzate utilizzando il profilo utente di [!DNL Target], che viene mantenuto tra sessioni e canali diversi, può fornire risultati potenti per la tua azienda.

Infine, solo lato server consente di utilizzare Adobe Experience Cloud e di perfezionare i tipi di pubblico a cui rivolgersi grazie ai segmenti di Audience Manager e Adobe Analytics.

Il diagramma seguente illustra l&#39;interazione tra il visitatore, il browser, at.js 2.5.0+ e la rete Edge [!DNL Adobe Target]. Questo diagramma di flusso acquisisce nuovi visitatori e visitatori di ritorno.

(Fare clic sull&#39;immagine per espanderla a larghezza intera.)

![Diagramma di flusso solo lato server](/help/dev/implement/client-side/atjs/on-device-decisioning/assets/server-side-only.png "Diagramma di flusso solo lato server"){zoomable="yes"}

L&#39;elenco seguente corrisponde ai numeri del diagramma:

| Passaggio | Descrizione |
| --- | --- |
| 1 | L&#39;ID visitatore di Experience Cloud viene recuperato dal [servizio Adobe Experience Cloud Identity](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=it&). |
| 2 | La libreria at.js viene caricata in modo sincrono e nasconde il corpo del documento.<br />   La libreria at.js può anche essere caricata in modo asincrono con un eventuale snippet prenascosto implementato sulla pagina. |
| 3 | La libreria at.js nasconde il corpo per evitare sfarfallii. |
| 4 | Viene effettuata una richiesta di caricamento della pagina che include tutti i parametri configurati, ad esempio (ECID, ID cliente, parametri personalizzati, profilo utente e così via). |
| 5 | Gli script di profilo vengono eseguiti e quindi inseriti nell&#39;archivio profili.<br />L&#39;archivio profili richiede tipi di pubblico idonei dalla libreria Pubblico (ad esempio, tipi di pubblico condivisi da Adobe Analytics, Adobe Audience Manager e così via).<br />Gli attributi del cliente vengono inviati all&#39;archivio profili in un processo batch. |
| 6 | L’archivio profili viene utilizzato per la qualifica del pubblico e il bucket per filtrare le attività. |
| 7 | Il contenuto risultante viene selezionato dopo che l&#39;esperienza è determinata dalle attività live di [!DNL Target]. |
| 8 | La libreria at.js nasconde gli elementi corrispondenti sulla pagina che sono associati all’esperienza di cui è necessario eseguire il rendering. |
| 9 | La libreria at.js visualizza il corpo in modo che il resto della pagina possa essere caricato per essere visualizzato dal visitatore. |
| 10 | La libreria at.js modifica il DOM per eseguire il rendering dell&#39;esperienza dall&#39;Edge Network [!DNL Target]. |
| 11 | L’esperienza viene riprodotta per il visitatore. |
| 12 | Viene caricata l’intera pagina web. |
| 13 | I dati Analytics vengono inviati ai server di raccolta dati. |
| 14 | I dati di destinazione vengono confrontati con i dati di Analytics tramite SDID ed elaborati nell’archivio dei rapporti di Analytics. I dati di Analytics possono quindi essere visualizzati sia in Analytics che in [!DNL Target] tramite i report [!UICONTROL Analytics for Target] (A4T). |

### Solo su dispositivo

Solo su dispositivo è il metodo decisionale che deve essere impostato in at.js 2.5.0+ quando [!UICONTROL decisioni su dispositivo] deve essere utilizzato solo in tutte le pagine web.

[!UICONTROL Le decisioni sul dispositivo] possono fornire le tue esperienze e attività di personalizzazione a una velocità sorprendente, perché derivano da un artefatto delle regole memorizzate nella cache che contiene tutte le attività idonee per [!UICONTROL le decisioni sul dispositivo].

Per ulteriori informazioni sulle attività idonee per [!UICONTROL le decisioni su dispositivo], consulta [Funzioni supportate in [!UICONTROL le decisioni su dispositivo]](/help/dev/implement/client-side/atjs/on-device-decisioning/supported-features.md).

Questo metodo decisionale deve essere utilizzato solo se le prestazioni sono altamente critiche in tutte le pagine che richiedono decisioni da Target. Inoltre, tieni presente che quando viene selezionato questo metodo decisionale, le attività [!DNL Target] che non sono idonee per [!UICONTROL le decisioni su dispositivo] non verranno consegnate o eseguite. La libreria at.js 2.5.0+ è configurata per cercare solo l’artefatto delle regole memorizzate nella cache per prendere decisioni.

Il diagramma seguente illustra l’interazione tra il visitatore, il browser, at.js 2.5.0+ e la rete CDN di Akamai. Il CDN di Akamai memorizza in cache l’artefatto delle regole per la prima visita del visitatore. Per la prima visita di pagina di un nuovo visitatore, l’artefatto delle regole JSON deve essere scaricato dalla rete CDN Akamai per essere memorizzato nella cache locale nel browser del visitatore. Una volta scaricato l’artefatto delle regole JSON, la decisione viene presa immediatamente senza una chiamata di rete di blocco. Il seguente diagramma di flusso acquisisce nuovi visitatori.

(Fare clic sull&#39;immagine per espanderla a larghezza intera.)

![Diagramma di flusso solo su dispositivo](/help/dev/implement/client-side/atjs/on-device-decisioning/assets/on-device-only.png "Diagramma di flusso solo su dispositivo"){zoomable="yes"}

L&#39;elenco seguente corrisponde ai numeri del diagramma:

>[!NOTE]
>
>I server di amministrazione di [!DNL Adobe Target] qualificano tutte le attività idonee per [!UICONTROL decisioni su dispositivo], generano l&#39;artefatto delle regole JSON e lo propagano alla rete CDN Akamai. Le attività vengono costantemente monitorate per rilevare aggiornamenti che generano un nuovo artefatto di regole JSON da propagare alla rete CDN di Akamai.

| Passaggio | Descrizione |
| --- | --- |
| 1 | L&#39;ID visitatore di Experience Cloud viene recuperato dal [servizio Adobe Experience Cloud Identity](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=it). |
| 2 | La libreria at.js viene caricata in modo sincrono e nasconde il corpo del documento.<br />La libreria at.js può anche essere caricata in modo asincrono con un eventuale snippet prenascosto implementato sulla pagina. |
| 3 | La libreria at.js nasconde il corpo per evitare sfarfallii. |
| 4 | La libreria at.js richiede di recuperare l’artefatto della regola JSON dal CDN Akamai più vicino al visitatore. |
| 5 | Il CDN di Akamai risponde con l’artefatto della regola JSON. |
| 6 | L’artefatto della regola JSON viene memorizzato nella cache locale nel browser del visitatore. |
| 7 | La libreria at.js interpreta l’artefatto della regola JSON ed esegue la decisione di recuperare l’esperienza e nasconde gli elementi testati. |
| 8 | La libreria at.js visualizza il corpo in modo che il resto della pagina possa essere caricato per essere visualizzato dal visitatore. |
| 9 | La libreria at.js manipola il DOM per eseguire il rendering dell’esperienza dall’artefatto della regola JSON memorizzato nella cache. |
| 10 | L’esperienza viene riprodotta per il visitatore. |
| 11 | Viene caricata l’intera pagina web. |
| 12 | I dati Analytics vengono inviati ai server di raccolta dati. I dati di destinazione vengono confrontati con i dati di Analytics tramite SDID ed elaborati nell’archivio dei rapporti di Analytics. I dati di Analytics possono quindi essere visualizzati sia in Analytics che in [!DNL Target] tramite i report [!UICONTROL Analytics for Target] (A4T). |

Il diagramma seguente illustra l’interazione tra il visitatore, il browser, at.js 2.5.0+, e l’artefatto della regola JSON memorizzato nella cache per l’hit pagina o la visita di ritorno del visitatore. Poiché l’artefatto delle regole JSON è già memorizzato nella cache e disponibile sul browser, la decisione viene presa immediatamente senza una chiamata di rete di blocco. Questo diagramma di flusso acquisisce la navigazione successiva della pagina o i visitatori di ritorno.

(Fare clic sull&#39;immagine per espanderla a larghezza intera.)

![Diagramma di flusso solo sul dispositivo per la navigazione nelle pagine successive e le visite ripetute](/help/dev/implement/client-side/atjs/on-device-decisioning/assets/on-device-only-subsequent.png "Diagramma di flusso solo sul dispositivo per la navigazione nelle pagine successive e le visite ripetute"){zoomable="yes"}

L&#39;elenco seguente corrisponde ai numeri del diagramma:

>[!NOTE]
>
>I server di amministrazione di [!DNL Adobe Target] qualificano tutte le attività idonee per [!UICONTROL decisioni su dispositivo], generano l&#39;artefatto delle regole JSON e lo propagano alla rete CDN Akamai. Le attività vengono costantemente monitorate per rilevare aggiornamenti che generano un nuovo artefatto di regole JSON da propagare alla rete CDN di Akamai.

| Passaggio | Descrizione |
| --- | --- |
| 1 | L&#39;ID visitatore di Experience Cloud viene recuperato dal [servizio Adobe Experience Cloud Identity](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=it). |
| 2 | La libreria at.js viene caricata in modo sincrono e nasconde il corpo del documento.<br />La libreria at.js può anche essere caricata in modo asincrono con un eventuale snippet prenascosto implementato sulla pagina. |
| 3 | La libreria at.js nasconde il corpo per evitare sfarfallii. |
| 4 | La libreria at.js interpreta l’artefatto della regola JSON ed esegue la decisione in memoria per recuperare l’esperienza. |
| 5 | Gli elementi testati sono nascosti. |
| 6 | La libreria at.js visualizza il corpo in modo che il resto della pagina possa essere caricato per essere visualizzato dal visitatore. |
| 7 | La libreria at.js manipola il DOM per eseguire il rendering dell’esperienza dall’artefatto della regola JSON memorizzato nella cache. |
| 8 | L’esperienza viene riprodotta per il visitatore. |
| 9 | Viene caricata l’intera pagina web. |
| 10 | I dati Analytics vengono inviati ai server di raccolta dati. I dati di destinazione vengono confrontati con i dati di Analytics tramite SDID ed elaborati nell’archivio dei rapporti di Analytics. I dati di Analytics possono quindi essere visualizzati sia in Analytics che in [!DNL Target] tramite i report [!UICONTROL Analytics for Target] (A4T). |

### Ibrido

Ibrido è il metodo decisionale che deve essere impostato in at.js 2.5.0+ quando è necessario eseguire sia [!UICONTROL decisioni su dispositivo] che attività che richiedono una chiamata alla rete Edge [!DNL Adobe Target].

Quando gestisci sia le attività di [!UICONTROL decisioning sul dispositivo] che le attività lato server, può essere un po&#39; complicato e noioso pensare a come distribuire ed eseguire il provisioning di [!DNL Target] nelle tue pagine. Con il metodo decisionale ibrido, [!DNL Target] sa quando deve effettuare una chiamata al server alla rete Edge [!DNL Adobe Target] per le attività che richiedono l&#39;esecuzione lato server e anche quando eseguire solo le decisioni su dispositivo.

L&#39;artefatto delle regole JSON include metadati per informare at.js se una mbox ha un&#39;attività lato server in esecuzione o un&#39;attività [!UICONTROL decisioning sul dispositivo]. Questo metodo decisionale assicura che le attività che intendi consegnare rapidamente vengano eseguite tramite [!UICONTROL decisioni su dispositivo] e che, per le attività che richiedono una personalizzazione basata su ML più potente, vengano eseguite tramite la rete Edge [!DNL Adobe Target].

Il diagramma seguente illustra l&#39;interazione tra il visitatore, il browser, at.js 2.5.0+, la rete CDN Akamai e l&#39;Edge Network [!DNL Adobe Target] per un nuovo visitatore che visita la pagina per la prima volta. La rimozione da questo diagramma consiste nel fatto che l&#39;artefatto delle regole JSON viene scaricato in modo asincrono mentre le decisioni vengono prese tramite la rete Edge [!DNL Adobe Target].

Questo approccio assicura che la dimensione dell’artefatto, che può includere molte attività, non influisca negativamente sulla latenza della decisione. Il download dell’artefatto delle regole JSON in modo sincrono e la decisione successiva può avere anche effetti negativi sulla latenza e può essere incoerente. Pertanto, il metodo di decisione ibrido è un consiglio sulle best practice per effettuare sempre una chiamata lato server per la decisione relativa a un nuovo visitatore e poiché l’artefatto delle regole JSON viene memorizzato nella cache in parallelo. Per tutte le visite di pagina e le visite di ritorno successive, le decisioni vengono prese dalla cache e nella memoria tramite l’artefatto delle regole JSON.

(Fare clic sull&#39;immagine per espanderla a larghezza intera.)

![Diagramma di flusso ibrido per un nuovo visitatore](/help/dev/implement/client-side/atjs/on-device-decisioning/assets/hybrid-first-time-visitor.png "Diagramma di flusso ibrido per un nuovo visitatore"){zoomable="yes"}

L&#39;elenco seguente corrisponde ai numeri del diagramma:

>[!NOTE]
>
>I server di amministrazione di [!DNL Adobe Target] qualificano tutte le attività idonee per [!UICONTROL decisioni su dispositivo], generano l&#39;artefatto delle regole JSON e lo propagano alla rete CDN Akamai. Le attività vengono costantemente monitorate per rilevare aggiornamenti che generano un nuovo artefatto di regole JSON da propagare alla rete CDN di Akamai.

| Passaggio | Descrizione |
| --- | --- |
| 1 | L&#39;ID visitatore di Experience Cloud viene recuperato dal [servizio Adobe Experience Cloud Identity](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=it). |
| 2 | La libreria at.js viene caricata in modo sincrono e nasconde il corpo del documento.<br />La libreria at.js può anche essere caricata in modo asincrono con un eventuale snippet prenascosto implementato sulla pagina. |
| 3 | La libreria at.js nasconde il corpo per evitare sfarfallii. |
| 4 | All&#39;Edge Network [!DNL Adobe Target] viene effettuata una richiesta di caricamento pagina, inclusi tutti i parametri configurati come (ECID, ID cliente, parametri personalizzati, profilo utente e così via). |
| 5 | In parallelo, at.js effettua una richiesta per recuperare l’artefatto della regola JSON dal CDN di Akamai più vicino al visitatore. |
| 6 | ([!DNL Adobe Target] Edge Network) Gli script di profilo vengono eseguiti e quindi inseriti nell&#39;archivio profili. L’archivio profili richiede un pubblico idoneo dalla libreria Pubblico (ad esempio, pubblico condiviso da Adobe Analytics, Adobe Audience Manager e così via). |
| 7 | Il CDN di Akamai risponde con l’artefatto della regola JSON. |
| 8 | L’archivio profili viene utilizzato per la qualifica del pubblico e il bucket per filtrare le attività. |
| 9 | Il contenuto risultante viene selezionato dopo che l&#39;esperienza è determinata dalle attività live di [!DNL Target]. |
| 10 | La libreria at.js nasconde gli elementi corrispondenti sulla pagina che sono associati all’esperienza di cui è necessario eseguire il rendering. |
| 11 | La libreria at.js visualizza il corpo in modo che il resto della pagina possa essere caricato per essere visualizzato dal visitatore. |
| 12 | La libreria at.js modifica il DOM per eseguire il rendering dell&#39;esperienza dall&#39;Edge Network [!DNL Target]. |
| 13 | L’esperienza viene riprodotta per il visitatore. |
| 14 | Viene caricata l’intera pagina web. |
| 15 | I dati Analytics vengono inviati ai server di raccolta dati. I dati di destinazione vengono confrontati con i dati di Analytics tramite SDID ed elaborati nell’archivio dei rapporti di Analytics. I dati di Analytics possono quindi essere visualizzati sia in Analytics che in [!DNL Target] tramite i report [!UICONTROL Analytics for Target] (A4T). |

Il diagramma seguente illustra l’interazione tra il visitatore, il browser, at.js 2.5.0+, e l’artefatto delle regole JSON memorizzate nella cache per una navigazione di pagina successiva o per una visita di ritorno. In questo diagramma, concentra l’attenzione solo sul caso d’uso in cui viene presa una decisione sul dispositivo per la successiva navigazione della pagina o visita di ritorno. Tieni presente che, a seconda delle attività live per determinate pagine, è possibile effettuare una chiamata lato server per eseguire decisioni lato server.

(Fare clic sull&#39;immagine per espanderla a larghezza intera.)

![Diagramma di flusso ibrido per la navigazione delle pagine successive e le visite ripetute](/help/dev/implement/client-side/atjs/on-device-decisioning/assets/hybrid-subsequent.png "Diagramma di flusso ibrido per la navigazione delle pagine successive e le visite ripetute"){zoomable="yes"}

L&#39;elenco seguente corrisponde ai numeri del diagramma:

>[!NOTE]
>
>I server di amministrazione di [!DNL Adobe Target] qualificano tutte le attività idonee per [!UICONTROL decisioni su dispositivo], generano l&#39;artefatto delle regole JSON e lo propagano alla rete CDN Akamai. Le attività vengono costantemente monitorate per rilevare aggiornamenti che generano un nuovo artefatto di regole JSON da propagare alla rete CDN di Akamai.

| Passaggio | Descrizione |
| --- | --- |
| 1 | L&#39;ID visitatore di Experience Cloud viene recuperato dal [servizio Adobe Experience Cloud Identity](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=it). |
| 2 | La libreria at.js viene caricata in modo sincrono e nasconde il corpo del documento.<br />La libreria at.js può anche essere caricata in modo asincrono con un eventuale snippet prenascosto implementato sulla pagina. |
| 3 | La libreria at.js nasconde il corpo per evitare sfarfallii. |
| 4 | Viene effettuata una richiesta per recuperare un’esperienza. |
| 5 | La libreria at.js conferma che l’artefatto della regola JSON è già stato memorizzato nella cache ed esegue la decisione in memoria per recuperare l’esperienza. |
| 6 | Gli elementi testati sono nascosti. |
| 7 | La libreria at.js visualizza il corpo in modo che il resto della pagina possa essere caricato per essere visualizzato dal visitatore. |
| 8 | La libreria at.js manipola il DOM per eseguire il rendering dell’esperienza dall’artefatto della regola JSON memorizzato nella cache. |
| 9 | L’esperienza viene riprodotta per il visitatore. |
| 10 | Viene caricata l’intera pagina web. |
| 11 | I dati Analytics vengono inviati ai server di raccolta dati. I dati di destinazione vengono confrontati con i dati di Analytics tramite SDID ed elaborati nell’archivio dei rapporti di Analytics. I dati di Analytics possono quindi essere visualizzati sia in Analytics che in [!DNL Target] tramite i report [!UICONTROL Analytics for Target] (A4T). |

## Come si abilita [!UICONTROL decisioning sul dispositivo]?

[!UICONTROL Le decisioni sul dispositivo] sono disponibili per tutti i [!DNL Target] clienti che utilizzano At.js 2.5.0+.

Per abilitare [!UICONTROL le decisioni sul dispositivo]:

>[!NOTE]
>
>Per abilitare o disabilitare l&#39;attivazione/disattivazione di Decisioning sul dispositivo, è necessario disporre del ruolo utente [amministratore o approvatore](https://experienceleague.adobe.com/docs/target/using/administer/manage-users/user-management.html?lang=it).

1. Fai clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Implementazione]** > **[!UICONTROL Dettagli account]**.
1. In **[!UICONTROL Dettagli account]**, attiva **[!UICONTROL Decisioning sul dispositivo]**.

   ![[!UICONTROL Attivazione/disattivazione decisioni sul dispositivo]](assets/on-device-decisioning-toggle.png)

   Se abiliti [!UICONTROL le decisioni su dispositivo], viene visualizzata l&#39;opzione &quot;Includi tutte le attività qualificate di [!UICONTROL decisioning sul dispositivo] esistenti nell&#39;artefatto&quot;.
1. (Condizionale) Attiva l&#39;opzione se vuoi che tutte le attività di [!DNL Target] live idonee per [!UICONTROL decisioning sul dispositivo] vengano incluse automaticamente nell&#39;artefatto.

   Lasciando questa opzione disattivata, devi ricreare e attivare tutte le [!UICONTROL attività decisioning sul dispositivo] affinché vengano incluse nell&#39;artefatto delle regole generato. In altre parole, qualsiasi attività in stato live prima di attivare l’interruttore On-Device Decisioning non è inclusa nell’artefatto delle regole.

Dopo aver attivato l&#39;interruttore Decisioning sul dispositivo, [!DNL Target] inizia a generare e propagare [artefatti regola](/help/dev/implement/client-side/atjs/on-device-decisioning/rule-artifact.md) per il client.

>[!WARNING]
>
>Assicurarsi di attivare l&#39;interruttore prima di inizializzare il SDK [!DNL Adobe Target] per utilizzare [!UICONTROL le decisioni sul dispositivo]. Gli artefatti della regola devono innanzitutto essere generati e propagati ai CDN Akamai affinché [!UICONTROL decisioning sul dispositivo] funzioni. La propagazione può richiedere da cinque a dieci minuti affinché il primo artefatto della regola venga generato e propagato alla rete CDN di Akamai.

## Come si configura at.js 2.5.0+ per utilizzare [!UICONTROL le decisioni su dispositivo]?

1. Fai clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Implementazione]** > **[!UICONTROL Dettagli account]**.
1. In **[!UICONTROL Metodi di implementazione]** > **[!UICONTROL Metodo di implementazione principale]**, fai clic su **[!UICONTROL Modifica]** accanto alla versione di at.js (deve essere at.js 2.5.0 o successiva).

   ![Modifica impostazioni metodo di implementazione principale](assets/main-implementation-method.png)

   >[!WARNING]
   >
   >Prima di modificare queste impostazioni predefinite, consulta l’Assistenza clienti per evitare di influenzare l’implementazione corrente.

1. Seleziona il metodo di decisione desiderato:

   * Solo lato server
   * Solo su dispositivo
   * Ibrido

   ![Modifica pannello impostazioni at.js](assets/global-settings.png)

### Impostazioni globali

È possibile configurare un metodo di decisione predefinito per tutte le [!DNL Target] decisioni. I vari metodi decisionali sono Solo lato server, Solo su dispositivo e Ibrido. Il metodo decisionale selezionato nell&#39;interfaccia utente [!DNL Target] è configurato in `window.targetGlobalSettings` nel campo `decisioningMethod`. Ulteriori informazioni su `decisioningMethod` in [targetGlobalSettings()](/help/dev/implement/client-side/atjs/atjs-functions/targetglobalsettings.md#decisioningmethod).

```javascript {line-numbers="true"}
<head> 
    <script type="text/javascript">

        window.targetGlobalSettings = { 
            clientCode: "yourClientCodeHere", 
            imsOrgId: "imsOrgId@AdobeOrg", 
            decisioningMethod: "on-device"

        }; 
    </script>

    <script type="text/javascript" src="at.js"></script> 
</head>
```

### Impostazione personalizzata

Se si imposta `decisioningMethod` in `window.targetGlobalSettings`, ma si desidera ignorare `decisioningMethod` per ogni decisione [!DNL Adobe Target] in base al caso d&#39;uso, è possibile eseguire questa procedura specificando `decisioningMethod` nella chiamata [getOffers()](/help/dev/implement/client-side/atjs/atjs-functions/adobe-target-getoffers-atjs-2.md) di at.js2.5.0+.

```javascript {line-numbers="true"}
adobe.target.getOffers({ 

  decisioningMethod:"on-device", 
  request: { 
    execute: { 
      mboxes: [ 
        { 
          index: 0, 
          name: "homepage" 
        } 
      ] 
    } 
 } 
});
```

>[!NOTE]
>
>Per utilizzare &quot;su dispositivo&quot; o &quot;ibrido&quot; come metodo decisionale nella chiamata getOffers(), accertati che l&#39;impostazione globale abbia `decisioningMethod` come &quot;su dispositivo&quot; o &quot;ibrido&quot;. La libreria at.js 2.5.0+ deve sapere se scaricare e memorizzare in cache l’artefatto delle regole JSON immediatamente dopo il caricamento sulla pagina. Se il metodo decisionale per l’impostazione globale è impostato su &quot;lato server&quot; e il metodo decisionale &quot;su dispositivo&quot; o &quot;ibrido&quot; viene passato alla chiamata getOffers(), at.js 2.5.0+ non avrà l’artefatto della regola JSON memorizzato nella cache per eseguire le decisioni su dispositivo.

### TTL cache artefatto

Target rappresenta le attività che si qualificano per [!UICONTROL le decisioni su dispositivo] come artefatto costituito da metadati, regole e condizioni. Questo artefatto viene memorizzato nella cache sulla rete CDN Akamai. Durante la prima visita dell&#39;utente, il browser dell&#39;utente scarica e memorizza in cache l&#39;artefatto che rappresenta le attività di [!UICONTROL decisioning sul dispositivo].

Nelle visite successive al sito, il browser controlla automaticamente se deve scaricare una versione più recente dell’artefatto. Questo controllo aggiunge latenza. Il valore TTL della cache degli artefatti definisce il numero di minuti necessari affinché il browser non controlli la presenza di un artefatto aggiornato dall’ultimo download riuscito. Più è lungo l&#39;intervallo di tempo, migliori saranno le prestazioni. Più breve è l’intervallo di tempo, migliore sarà l’aggiornamento dei dati, ma a costo di una latenza aggiuntiva.

## Come posso sapere se un&#39;attività è idonea a [!UICONTROL decisioni su dispositivo]?

Dopo aver creato un&#39;attività idonea per [!UICONTROL le decisioni su dispositivo], nella pagina Panoramica dell&#39;attività è visibile un&#39;etichetta che indica Idonea per le decisioni su dispositivo.

![Etichetta idonea per Decisioning sul dispositivo nella pagina Panoramica dell&#39;attività.](assets/on-device-decisioning-eligible-label.png)

Questa etichetta non significa che l&#39;attività verrà sempre recapitata tramite [!UICONTROL decisioning sul dispositivo]. Questa attività verrà eseguita sul dispositivo solo quando at.js 2.5.0+ è configurato per l&#39;utilizzo di [!UICONTROL decisioning sul dispositivo]. Se at.js 2.5.0+ non è configurato per l’utilizzo su dispositivo, questa attività verrà comunque consegnata tramite una chiamata al server effettuata da at.js.

È possibile filtrare tutte le attività idonee per [!UICONTROL le decisioni su dispositivo] nella pagina Attività tramite il filtro Idoneo per le decisioni su dispositivo.

![Filtro idoneo per Decisioning sul dispositivo nella pagina Attività.](assets/on-device-decisioning-filter.png)

>[!NOTE]
>
>Dopo aver creato e attivato un&#39;attività idonea per [!UICONTROL decisioning sul dispositivo], possono essere necessari da cinque a dieci minuti prima che venga inclusa nell&#39;artefatto delle regole generato e propagato al punto di presenza della rete CDN di Akamai.

## Riepilogo dei passaggi per garantire che le mie attività di [!UICONTROL decisioning sul dispositivo] siano consegnate tramite At.js 2.5.0+?

1. Accedi all&#39;interfaccia utente di [!DNL Adobe Target] e passa a **[!UICONTROL Amministrazione]** > **[!UICONTROL Implementazione]** > **[!UICONTROL Dettagli account]** per abilitare l&#39;opzione **[!UICONTROL Decisioning sul dispositivo]**.
1. Abilita l&#39;interruttore **[!UICONTROL &quot;Includi tutte le [!UICONTROL attività qualificate per le decisioni su dispositivo] esistenti nell&#39;artefatto&quot;]**.

   La prima generazione di artefatti con regole JSON può richiedere fino a 10 minuti.

1. Crea e attiva un tipo di attività [supportato da [!UICONTROL decisioning sul dispositivo]](/help/dev/implement/client-side/atjs/on-device-decisioning/supported-features.md) e verifica che sia idoneo per [!UICONTROL decisioning sul dispositivo].
1. Impostare il **[!UICONTROL metodo di decisione]** su **[!UICONTROL &quot;ibrido&quot;]** o **[!UICONTROL &quot;solo su dispositivo&quot;]** tramite l&#39;interfaccia utente delle impostazioni di at.js.
1. Scarica e distribuisci at.js 2.5.0+ nelle tue pagine.



