# DeliveryBot - Sistema de Puntos de Lealtad ☕

Bienvenido al repositorio de la actualización de **DeliveryBot**. En esta versión hemos implementado un sistema de recompensas para fidelizar a nuestros clientes.

## Update: Examen [Número]

Esta actualización incluye la lógica necesaria para que los usuarios acumulen puntos por cada compra realizada a través de Telegram y puedan consultar su saldo disponible.

### ⚙️ Lógica Implementada

1. **Lógica de Cálculo:**
   En el flujo de confirmación de pedido, se calcula la cantidad de puntos ganados basándose en el total de la compra. La regla de negocio dicta que por cada **$5.00 gastados**, el usuario recibe **1 punto**. Para esto se utilizó un nodo *Set* con la expresión matemática `Math.floor(total / 5)`.

2. **Persistencia (Google Sheets):**
   Una vez calculados los puntos de la compra actual, el sistema realiza una consulta a la hoja `USUARIOS` filtrando por el `telegram_id` del cliente. Posteriormente, suma los puntos nuevos al balance existente y actualiza la hoja para mantener el historial intacto.

3. **Interfaz:**
   Se actualizó el menú principal del bot. Ahora los usuarios ven una nueva opción interactiva para consultar sus beneficios:
   `🏆 4. Ver mis Puntos`

4. **Respuesta del Bot:**
   Al usar la nueva opción del menú o enviar el comando de puntos, el bot procesa el nombre y saldo del usuario para responder de manera personalizada:
   > "Hola [Nombre], actualmente tienes 🏆 [Puntos] puntos acumulados. ¡Sigue comprando para canjear premios!"

---

### 📸 Capturas de Pantalla y Evidencias

*Nota: Reemplaza las rutas de las imágenes con las capturas de tu proyecto.*

- **Nodos nuevos en el canvas de n8n:**
  *(Muestra los nodos de cálculo, búsqueda y actualización de Google Sheets)*
  `![Nodos n8n](ruta/a/tu/captura_n8n.png)`

- **Prueba exitosa en Telegram:**
  *(Mensaje recibido en la app mostrando los puntos exactos)*
  `![Prueba Telegram](ruta/a/tu/captura_telegram.png)`

- **Evidencia en Google Sheets:**
  *(Hoja USUARIOS con el balance de puntos de lealtad actualizado)*
  `![Evidencia Google Sheets](ruta/a/tu/captura_sheets.png)`

---

### 🚀 Pruébalo en Vivo
Done! Congratulations on your new bot.
Puedes interactuar con el bot y probar el sistema de lealtad directamente en Telegram:
👉 [t.me/examen_s2_bot](https://t.me/examen_s2_bot)
