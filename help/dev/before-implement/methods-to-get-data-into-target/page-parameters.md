---
keywords: implementare, implementare, configurare, configurare, parametri di pagina
description: Ottieni dati in [!DNL Target] utilizzando i parametri di pagina.
title: Come posso inserire dati in [!DNL Target] utilizzando i parametri di pagina?
feature: Implementation
exl-id: 9bb7157e-a938-4150-8a15-c9bf0a0e2296
TQID: https://experienceleague.adobe.com/CYhZOFnli-DmREOOZGE2aGNn3x7BJ7uwGA2vfwUSnOk
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: f6df325aff4a2eb9321b86778d102737493e63bb
workflow-type: tm+mt
source-wordcount: '399'
ht-degree: 31%
---
# Parametri di pagina

I parametri di pagina (detti anche &quot;parametri mbox&quot;) sono coppie nome/valore passate direttamente attraverso il codice della pagina e non memorizzate nel profilo del visitatore per utilizzi futuri.

I parametri di pagina sono utili per inviare dati di pagina a [!DNL Adobe Target] che non devono essere memorizzati con il profilo del visitatore per utilizzi futuri di targeting. Questi valori vengono invece utilizzati per descrivere la pagina o l&#39;azione che l&#39;utente ha assunto nella pagina specifica.

## Formato

I parametri di pagina vengono passati in [!DNL Target] tramite una chiamata al server come coppia nome/valore stringa. I nomi dei parametri e i valori sono personalizzabili (anche se ci sono alcuni “nomi riservati” per usi specifici).

Ecco alcuni esempi di parametri di pagina

* `page=productPage`

* `categoryId=homeLoans`

## Casi d’uso di esempio

* **Pagine dei prodotti**: invia informazioni sul prodotto specifico visualizzato (questo metodo è il modo in cui funzionano i consigli)
* **Dettagli ordine**: invia ID ordine, orderTotal e così via, per la raccolta ordini
* **Affinità tra categorie**: invia informazioni visualizzate per categoria a [!DNL Target] per conoscere l&#39;affinità dell&#39;utente a particolari categorie di siti
* **Dati di terze parti**: invia informazioni da fonti di dati di terze parti, ad esempio i provider di targeting del meteo, i dati dell’account (DemandBase), i dati demografici (ad esempio Experian) e altro ancora.

## Vantaggi del metodo

I dati vengono inviati a [!DNL Target] in tempo reale e possono essere utilizzati nella stessa chiamata al server dei dati in cui vengono inseriti.

## Avvertenze

* Richiede l&#39;aggiornamento del codice della pagina (direttamente o tramite un sistema di gestione dei tag).
* Se i dati devono essere utilizzati per il targeting in una chiamata successiva alla pagina o al server, devono essere tradotti in uno script di profilo.
* Le stringhe di query possono contenere solo caratteri in base allo standard [Internet Engineering Task Force (IETF)](https://www.ietf.org/rfc/rfc3986.txt).

  Oltre ai caratteri menzionati nel sito IETF, [!DNL Target] consente i seguenti caratteri nelle stringhe di query:

  `< > # % " { } | \ ^ [ ] `

  Tutto il resto deve avere la codifica URL. Lo standard specifica il seguente formato ( [https://www.ietf.org/rfc/rfc1738.txt](https://www.ietf.org/rfc/rfc1738.txt) ), come illustrato di seguito:

  ![Alt immagine](assets/ietf1.png)

  Oppure, l&#39;elenco completo per semplicità:

  ![Alt immagine](assets/ietf2.png)

## Esempi di codice

targetPageParamsAll (aggiunge i parametri a tutte le chiamate mbox nella pagina):

`function targetPageParamsAll() { return "param1=value1&param2=value2&p3=hello%20world";`

targetPageParams (aggiunge i parametri alla MBOX globale nella pagina):

`function targetPageParams() { return "param1=value1&param2=value2&p3=hello%20world";`

## Collegamenti alle informazioni rilevanti

Consigli: [Implementazione in base al tipo di pagina](https://experienceleague.adobe.com/docs/target/using/recommendations/plan-implement.html?lang=it)

Conferma ordine: [Tracciare le conversioni](../../implement/client-side/atjs/how-to-deployatjs/implement-target-without-a-tag-manager.md#track-conversions)

Affinità tra categorie: [Affinità tra categorie](https://experienceleague.adobe.com/docs/target/using/audiences/visitor-profiles/category-affinity.html?lang=it)
