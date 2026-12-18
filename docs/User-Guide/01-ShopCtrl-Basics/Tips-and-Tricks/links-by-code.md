---
sidebar_position: 3
slug: /docs/links-by-code
description: "Open an order, offer or shipment in ShopCtrl with a link that uses the order number, offer number or shipping code instead of the internal ID."
---

# Links by Order, Offer or Shipping Code

You can open an order, an offer or a shipment in ShopCtrl with a link that contains the **code you see on screen**, such as the order number. You don't need to know the internal ID or the shop.

This is useful when you keep lists outside ShopCtrl, for example in Excel, a report or a dashboard. Add a link to each row and it opens the matching record in ShopCtrl.

:::tip
If you already have the record open in ShopCtrl, it is quicker to copy its link with **Ctrl** + click on the tab name. See [Hotkeys and Deep Links](/docs/hotkeys#link-to-a-specific-page).
:::

---

## Link Parameters

Add one of these parameters to your ShopCtrl address:

| Parameter | Opens | Example |
|-----------|-------|---------|
| `OrderCode` | Order details | `https://{your-shopctrl-domain}?OrderCode=25000123` |
| `OfferCode` | Offer details | `https://{your-shopctrl-domain}?OfferCode=OFF000045` |
| `ShippingCode` | Shipment details | `https://{your-shopctrl-domain}?ShippingCode=25000123_S1` |

### Limit the Search to One or More Shops (Optional)

Add `ShopId` to search only in specific shops. For more than one shop, separate the shop IDs with commas.

| Example | Searches in |
|---------|-------------|
| `?OrderCode=25000123` | All shops you have access to |
| `?OrderCode=25000123&ShopId=3` | Shop 3 only |
| `?OrderCode=25000123&ShopId=3,7` | Shops 3 and 7 |

For a shipment, the shop is the shop of its order.

:::note
`ShopId` is only needed when the same code is used in several shops and you want one of them. Without `ShopId`, all matching records open.
:::

---

## What Happens When You Open the Link

* **One match**: the record opens in a detail tab.
* **The same code in more than one shop**: each match opens in its own tab, up to **10** tabs.
* **No match**: an error window shows the code that was not found, and the shop ID if you gave one. For example: *No order found with code '25000123' in shop ID 3.*
* **Not logged in**: you first see the login page. After you log in, the record opens.

### Which Records Can Be Opened

* Only records in **shops you have access to**. This is also true when the link has a `ShopId`: a shop you don't have access to is skipped. If no shop is left, you get the "not found" message.
* Records in **inactive shops** can be opened, as long as you have access to the shop.
* **Deleted** orders, offers and shipments are never opened. A shipment of a deleted order is not opened either.

---

## Codes with Special Characters

Some characters have a special meaning in a web address. If a code contains one of them, replace it as shown below, or the code will not be found.

| Character | Write as | Example |
|-----------|----------|---------|
| `#` | `%23` | Order `#1001` → `?OrderCode=%231001` |
| `&` | `%26` | Offer `A&B-12` → `?OfferCode=A%26B-12` |
| `+` | `%2B` | Order `100+1` → `?OrderCode=100%2B1` |
| space | `%20` | Order `NL 1001` → `?OrderCode=NL%201001` |

Spaces before or after the code are ignored.

:::tip Build links in Excel
Use `HYPERLINK` together with `ENCODEURL`. Excel then replaces the special characters for you. With the order number in cell A2:

`=HYPERLINK("https://{your-shopctrl-domain}?OrderCode=" & ENCODEURL(A2), A2)`
:::

---

## Several Codes in One Link

You can combine the parameters, for example `?OrderCode=25000123&ShippingCode=25000120_S1`. Everything that is found opens. Codes that are not found are listed together in one error window.

:::caution
`ShopId` applies to **all** codes in the same link. If the order and the shipment are in different shops, use two separate links.
:::
