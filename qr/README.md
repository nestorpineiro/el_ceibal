# QRs para clientes · El Ceibal

Batería de QRs públicos para el mostrador, las bolsas, las redes y los carteles.
**El APK del backend no está acá y no se comparte:** se instala sólo en el
teléfono del dueño.

## Archivos

| QR | Archivo | Destino | Para qué |
|---|---|---|---|
| Carta web | `qr-carta.svg` / `.png` | <https://nestorpineiro.github.io/el_ceibal/> | Ver la carta en el navegador, sin instalar nada |
| App Android | `qr-app.svg` / `.png` | <https://github.com/nestorpineiro/el_ceibal/releases/latest/download/El_Ceibal_Cliente.apk> | Descargar el menú con carrito y pedido firmado |
| WhatsApp | `qr-whatsapp.svg` / `.png` | <https://wa.me/541160119516> | Abrir el chat del local |
| Teléfono | `qr-telefono.svg` / `.png` | `tel:+541160119516` | Llamar al local |
| Mapa | `qr-mapa.svg` / `.png` | <https://www.openstreetmap.org/?mlat=-34.6052461&mlon=-58.4171009#map=18/-34.6052461/-58.4171009> | Cómo llegar (OpenStreetMap) |
| Pago | `qr-pago.svg` / `.png` | <https://nestorpineiro.github.io/el_ceibal/pago.html> | Alias **PALPA55**, titular **El Ceibal** y pasos |
| Privacidad | `qr-privacidad.svg` / `.png` | <https://nestorpineiro.github.io/el_ceibal/privacidad.html> | Aviso de privacidad y derechos |
| Catálogo WhatsApp | `qr-catalogo.svg` / `.png` | <https://wa.me/c/541160119516> | Opcional: sólo si el catálogo está cargado en WhatsApp Business |

La hoja imprimible es **`hoja-qr.html`**. En el sitio publicado queda en
<https://nestorpineiro.github.io/el_ceibal/qr/hoja-qr.html>.

## Cómo usarlos

1. Abrí `hoja-qr.html` y tocá **Imprimir hoja**.
2. Imprimí en **A4, sin escalar** (100 %). Los QR tienen corrección de errores alta.
3. Poné la hoja en el mostrador, en las bolsas de entrega o compartila por WhatsApp.
4. Para redes o stickers, usá los `.png`; para imprenta, los `.svg`.

## Regenerar

Requiere `qrencode`:

```bash
cd qr
qrencode -l H -s 16 -m 4 -o qr-carta.png "https://nestorpineiro.github.io/el_ceibal/"
qrencode -l H -m 4 -t SVG -o qr-carta.svg "https://nestorpineiro.github.io/el_ceibal/"
# ... repetir con cada URL de la tabla
```

Si cambia el WhatsApp, el alias, la dirección o la URL del sitio, hay que
regenerar los QRs afectados y volver a imprimir la hoja.

## Opcionales

Se pueden agregar si el dueño pasa los datos:

- Instagram, Facebook y reseña de Google.
- WiFi para clientes (`WIFI:T:WPA;S:...;P:...;;`).
- Un QR con el alias **PALPA55** en texto, para copiar (no inicia un pago).
- Una hoja con el logo del local o formato sticker.

## Seguridad

- No hay ningún QR al **APK del backend**, al panel de administración, al token
  ni a los datos de clientes.
- El único alias para transferir es **PALPA55**, titular **El Ceibal**.
- La carta web es de sólo lectura: para el carrito y la firma del pedido hay que
  usar la app.
