---
"@mafesoftware/mercadopago-ar": minor
---

El webhook contesta 200 a los avisos IPN (`?id=&topic=`, sin `data.id`) y no los procesa: MP documenta que su firma no se puede validar, y con 401 los reintentaba durante días. El evento llega igual por el Webhook, que sí se valida.
