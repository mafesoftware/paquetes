---
"@mafesoftware/mercadopago-ar": minor
---

La firma del webhook se valida como la documenta MP: el `id:` sale solo del `data.id` de la query, y el par que no viene en el aviso se omite del manifiesto. Los avisos IPN (`?id=…&topic=…`) legítimos ya no se rechazan con 401 ni los reintenta MP durante días. `verificarFirmaWebhook` con `dataId` o `requestId` en `null` ahora valida el manifiesto sin ese par en vez de devolver `false`. Un 401 deja un `console.warn` con el tipo de aviso y qué traía.
