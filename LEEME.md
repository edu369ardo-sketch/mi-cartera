# Mi Cartera: ventas a crédito y cobranza

App para iPhone que se instala desde Safari. **Todos los datos se guardan solo en el teléfono.**
No hay servidor, base de datos en la nube ni cuentas, y no cuesta nada.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la app |
| `manifest.json` | Nombre e ícono al instalarla |
| `sw.js` | Hace que abra sin internet |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Íconos |

---

## 1. Publicar la app gratis (solo se hace una vez)

El iPhone necesita abrir la app desde una dirección `https://` para poder instalarla. Lo que se publica es
**solo la app vacía**. Los clientes y los pagos nunca salen del teléfono.

**GitHub Pages (gratis):**

1. Crea una cuenta en https://github.com (gratis).
2. Toca **New repository**. Nombre: `mi-cartera`. Márcalo como **Public**. Toca **Create repository**.
3. Toca **uploading an existing file** y arrastra los 6 archivos de esta carpeta (no hace falta subir este LEEME).
   Toca **Commit changes**.
4. Ve a **Settings → Pages**. En *Branch* elige `main` y `/ (root)`, y toca **Save**.
5. Espera 1 o 2 minutos. Tu app quedará en: `https://TU-USUARIO.github.io/mi-cartera/`

> Nota: como el repositorio es público, cualquiera podría ver el *código* de la app, pero **no los datos**,
> porque esos nunca se suben.

## 2. Instalarla en el iPhone de ella

1. Abre la dirección anterior en **Safari** (tiene que ser Safari, no Chrome).
2. Toca el botón **Compartir** (el cuadro con flecha hacia arriba).
3. Toca **Agregar a pantalla de inicio** y luego **Agregar**.
4. Desde ahora, ábrela **siempre desde el ícono "Mi Cartera"**.

⚠️ Lo que se capture en la pestaña de Safari y lo que se capture en el ícono instalado se guardan por separado.
Que siempre use el ícono.

## 3. Respaldos (¡muy importante!)

Como todo vive en el teléfono, si se pierde o se cambia el teléfono, el respaldo es lo único que queda.

- **Cartera → Guardar respaldo** crea un archivo `.json`. Guárdalo en **Archivos/iCloud Drive** o mándatelo por WhatsApp.
- La app muestra un aviso naranja si pasa más de una semana sin respaldo.
- Para recuperar todo en un teléfono nuevo: instala la app y luego **Cartera → Restaurar respaldo**.

## 4. Cómo se usa

- **Botón rosa ＋ (abajo al centro), Nuevo pedido:** va paso a paso, una pregunta por pantalla: cliente (nombre y
  WhatsApp) → qué pidió y tipo → pesos o dólares → precio de venta → ¿hubo enganche? → plazos (semanal, cada 15
  días o el día X de cada mes) → notas y resumen. No deja avanzar si falta algo.
- **Inicio:** primero a quién le toca pagar hoy, luego los atrasados, luego los próximos 7 días y al final los
  recibos del día. El ícono de la app muestra un numerito con cuántos cobros hay pendientes hoy.
- **Vista previa de PDFs:** al generar un recibo (o cualquier reporte) se abre el PDF en pantalla con el botón
  *Compartir PDF*, que abre el menú del iPhone para mandarlo por WhatsApp, correo, etc.
- **Varios pedidos por cliente:** si alguien que va a la mitad de un pago pide otra cosa, se usa *"Agregar otro
  pedido"*. Cada pedido tiene su propia cuenta (C-001, C-002…), sus plazos y sus recibos.
- **Calendario:** cada día tiene puntos que indican si hay pagos vencidos (rojo), por cobrar (rosa) o pagados
  (verde). Al tocar un día se ve quién paga y el botón **"Ya me pagó"**.
- **Recibos:** un pago **solo se marca como pagado si se genera un recibo** con folio (R-0001…). En el recibo se
  anota cuánto fue en efectivo, cuánto por transferencia (y de qué cuenta) y cuánto en dólares, con el tipo de
  cambio. Todo se convierte a la moneda del pedido. Después se comparte en PDF o se avisa por WhatsApp.
- **PDFs a nombre de Erika Estrada:** estado de cuenta ("Van 7 de 10 pagos", calendario con fecha y folio de cada
  pago, el desglose de cada recibo y lo que queda), recibo de pago, reporte de cartera y cobros del mes.
- **Cada recibo trae el resumen de la cuenta:** cuánto lleva pagado, cuánto falta, en qué pago va y el historial
  de todos los pagos anteriores de ese pedido, con lo que quedaba después de cada uno.
- **Historial del cliente:** en la página del cliente, el botón *Historial* muestra todos sus pagos de todas sus
  cuentas, mes por mes, y se puede compartir en PDF.
- **Modo claro y oscuro:** con el botón de luna o sol arriba, o en Cartera → Ajustes (Automático, Claro u Oscuro).
- **Ajustes:** nombre y giro (salen en los PDF), tipo de cambio habitual y texto del recordatorio de WhatsApp.

## 5. Actualizar la app más adelante

Cambia `index.html` en GitHub (subiendo la versión nueva). Ella solo tiene que abrir la app con internet y la
actualización se descarga sola. **Sus datos no se tocan.** Si cambias `sw.js`, sube también el número de
`CACHE = 'mi-cartera-v1'` a `v2`.

## Probarla en tu computadora

En esta carpeta, ejecuta `python -m http.server 8000` y abre http://localhost:8000.
En la pantalla de bienvenida puedes tocar *"Ver cómo funciona con ejemplos"* para cargar clientes de prueba,
y después borrarlos en **Cartera → Ajustes → Borrar todos los datos**.
