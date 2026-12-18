---
sidebar_position: 3
slug: /docs/links-by-code
description: "Open een order, offerte of zending in ShopCtrl met een link die het ordernummer, offertenummer of de verzendcode gebruikt in plaats van het interne ID."
---

# Links op order-, offerte- of verzendcode

U kunt een order, een offerte of een zending in ShopCtrl openen met een link die de **code bevat die u op het scherm ziet**, zoals het ordernummer. U hoeft het interne ID of de shop niet te kennen.

Dit is handig als u lijsten buiten ShopCtrl bijhoudt, bijvoorbeeld in Excel, een rapport of een dashboard. Voeg aan elke regel een link toe en die opent het bijbehorende record in ShopCtrl.

:::tip
Heeft u het record al open in ShopCtrl? Dan kopieert u de link sneller met **Ctrl** + klik op de tabbladnaam. Zie [Sneltoetsen en deeplinks](/docs/hotkeys#link-to-a-specific-page).
:::

---

## Linkparameters {#link-parameters}

Voeg een van deze parameters toe aan uw ShopCtrl-adres:

| Parameter | Opent | Voorbeeld |
|-----------|-------|-----------|
| `OrderCode` | Orderdetails | `https://{your-shopctrl-domain}?OrderCode=25000123` |
| `OfferCode` | Offertedetails | `https://{your-shopctrl-domain}?OfferCode=OFF000045` |
| `ShippingCode` | Zendingdetails | `https://{your-shopctrl-domain}?ShippingCode=25000123_S1` |

### Zoeken beperken tot een of meer shops (optioneel) {#limit-the-search-to-one-or-more-shops-optional}

Voeg `ShopId` toe om alleen in bepaalde shops te zoeken. Scheid de shop-ID's met komma's als u meer dan één shop opgeeft.

| Voorbeeld | Zoekt in |
|-----------|----------|
| `?OrderCode=25000123` | Alle shops waartoe u toegang heeft |
| `?OrderCode=25000123&ShopId=3` | Alleen shop 3 |
| `?OrderCode=25000123&ShopId=3,7` | Shops 3 en 7 |

Bij een zending is de shop de shop van de bijbehorende order.

:::note
`ShopId` is alleen nodig als dezelfde code in meerdere shops voorkomt en u er één van wilt openen. Zonder `ShopId` worden alle gevonden records geopend.
:::

---

## Wat er gebeurt als u de link opent {#what-happens-when-you-open-the-link}

* **Eén resultaat**: het record wordt geopend in een detailtabblad.
* **Dezelfde code in meer dan één shop**: elk resultaat wordt geopend in een eigen tabblad, maximaal **10** tabbladen.
* **Geen resultaat**: een foutvenster toont de code die niet is gevonden, en het shop-ID als u dat heeft opgegeven. De melding is in het Engels, bijvoorbeeld: *No order found with code '25000123' in shop ID 3.*
* **Niet ingelogd**: u ziet eerst de inlogpagina. Na het inloggen wordt het record geopend.

### Welke records kunnen worden geopend {#which-records-can-be-opened}

* Alleen records in **shops waartoe u toegang heeft**. Dit geldt ook als de link een `ShopId` bevat: een shop waartoe u geen toegang heeft, wordt overgeslagen. Blijft er geen shop over, dan krijgt u de melding dat er niets is gevonden.
* Records in **inactieve shops** kunnen worden geopend, zolang u toegang heeft tot de shop.
* **Verwijderde** orders, offertes en zendingen worden nooit geopend. Een zending van een verwijderde order wordt ook niet geopend.

---

## Codes met speciale tekens {#codes-with-special-characters}

Sommige tekens hebben een speciale betekenis in een webadres. Bevat een code een van deze tekens, vervang het dan zoals hieronder, anders wordt de code niet gevonden.

| Teken | Schrijf als | Voorbeeld |
|-------|-------------|-----------|
| `#` | `%23` | Order `#1001` → `?OrderCode=%231001` |
| `&` | `%26` | Offerte `A&B-12` → `?OfferCode=A%26B-12` |
| `+` | `%2B` | Order `100+1` → `?OrderCode=100%2B1` |
| spatie | `%20` | Order `NL 1001` → `?OrderCode=NL%201001` |

Spaties voor of na de code worden genegeerd.

:::tip Links maken in Excel
Gebruik `HYPERLINK` samen met `URL.CODEREN` (in de Engelse versie van Excel: `ENCODEURL`). Excel vervangt de speciale tekens dan voor u. Met het ordernummer in cel A2:

`=HYPERLINK("https://{your-shopctrl-domain}?OrderCode=" & URL.CODEREN(A2); A2)`
:::

---

## Meerdere codes in één link {#several-codes-in-one-link}

U kunt de parameters combineren, bijvoorbeeld `?OrderCode=25000123&ShippingCode=25000120_S1`. Alles wat wordt gevonden, wordt geopend. Codes die niet zijn gevonden, worden samen in één foutvenster getoond.

:::caution
`ShopId` geldt voor **alle** codes in dezelfde link. Staan de order en de zending in verschillende shops, gebruik dan twee aparte links.
:::
