# Changelog

## 0.3.0

### Minor Changes

- dad56c7: El webhook contesta 200 a los avisos IPN (`?id=&topic=`, sin `data.id`) y no los procesa: MP documenta que su firma no se puede validar, y con 401 los reintentaba durante días. El evento llega igual por el Webhook, que sí se valida.

## 0.2.0

### Minor Changes

- 7cf4d9f: La firma del webhook se valida como la documenta MP: el `id:` sale solo del `data.id` de la query, y el par que no viene en el aviso se omite del manifiesto. Los avisos IPN (`?id=…&topic=…`) legítimos ya no se rechazan con 401 ni los reintenta MP durante días. `verificarFirmaWebhook` con `dataId` o `requestId` en `null` ahora valida el manifiesto sin ese par en vez de devolver `false`. Un 401 deja un `console.warn` con el tipo de aviso y qué traía.

## 0.1.1

### Patch Changes

- Agrega la condición `"default"` a cada entrada de `exports` (raíz y subpaths,
  como `/drizzle` o `/next`), justo después de `"import"`.
  
  Sin esto, `drizzle-kit generate` (y cualquier otro loader que resuelva vía
  CJS, incluido `require(esm)` de Node ≥22) fallaba con
  `ERR_PACKAGE_PATH_NOT_EXPORTED` al importar, por ejemplo,
  `@mafesoftware/tenant/drizzle` desde un `schema.ts`: el `exports` map solo
  tenía condiciones `types` e `import`, y ninguna que un resolver CJS supiera
  interpretar.
  
  `"default"` apunta al mismo archivo `.js` que `"import"` — el paquete sigue
  siendo ESM puro, no se agrega ningún build CJS — pero al ser la condición de
  más baja prioridad, un loader que no entiende `"import"` cae en ella igual.
  
  Sin cambios de API pública.

## 0.1.0

Integración de Mercado Pago para Argentina: Checkout Pro (`crearPreferencia`
con comisión opcional), OAuth de marketplace (`iniciarVinculacion`,
`resolverVinculacion`, `canjearCodigo`, `refrescarToken`), verificación de la
firma del webhook (`verificarFirmaWebhook`), lectura normalizada del aviso
(`leerNotificacion`) y el orquestador idempotente
(`procesarNotificacionDePago`, `reconciliarPago`). Adaptador `/next` con la
ruta del webhook y el andamio del OAuth.
