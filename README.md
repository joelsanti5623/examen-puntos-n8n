TutorBot_n8n - Sistema de Puntos

Bot de gestión de tutorías en Telegram automatizado con n8n y Google Sheets.

Update: Examen [1]

Resumen de cambios realizados

Para implementar el sistema de recompensas por tutorías completadas y permitir que los estudiantes consulten su saldo desde Telegram, se realizaron modificaciones en la estructura de datos de Google Sheets, en la lógica del bot en JavaScript y en la arquitectura del flujo en n8n:

1. Cambios en Google Sheets (TutorBot_n8n)

Hoja TUTORIAS: Se añadió la columna de control estado_puntos (valores "si" / "no") para llevar el registro de qué sesiones finalizadas ya otorgaron recompensa y evitar sumas duplicadas.

Hoja ESTUDIANTES: Se utilizó la columna puntos para almacenar y actualizar el saldo acumulado de cada estudiante identificado por su telegram_user.

2. Rama automatizada de asignación de puntos (n8n)

Disparador y lectura (Schedule Trigger1 + Get row(s) in sheet4): Se creó una rama programada que consulta periódicamente las filas de la hoja TUTORIAS.

Filtro de validación (If1): Se configuró una condición doble para procesar únicamente las tutorías que cumplan:

estado igual a "Finalizada".

estado_puntos distinto de "si".

Cálculo de saldo (Get row(s) in sheet11 + nodo nuevos_puntos): Se consulta la fila del estudiante en ESTUDIANTES mediante telegram_user y se calcula el nuevo total sumando +10 puntos al valor existente (Number(puntos || 0) + 10).

Actualización en cascada (Append or update row in sheet3 y sheet7):

Actualiza la columna puntos del estudiante en ESTUDIANTES haciendo match por telegram_user.

Actualiza la columna estado_puntos a "si" en TUTORIAS haciendo match por id_tutoria para bloquear reprocesamientos futuros.

3. Comando /puntos en el bot de Telegram

Lógica en JavaScript (Code in JavaScript):

Se incorporaron /puntos, mis puntos y puntos a la lista de comandos reconocidos.

Se agregó un bloque condicional que lee el saldo actual (est.puntos), construye el mensaje personalizado de respuesta y retorna accion: "ver_puntos" sin alterar el estado de registro del estudiante.

Se actualizó el mensaje de bienvenida tras el registro para informar al usuario sobre la disponibilidad del comando /puntos.

Enrutamiento (Switch): Se añadió la regla Routing Rule 6 evaluando {{ $json.accion }} is equal to ver_puntos.

Respuesta al usuario (Send a text message4): Se conectó la nueva salida del Switch a un nodo de Telegram configurado con Chat ID: {{ $json.chatId }}, Text: {{ $json.mensajeRespuesta }} y Parse Mode: Markdown para formatear el texto en negrita.

Archivos y evidencias en el repositorio

Workflow exportado: TutorBot_n8n (3).json

Nodos nuevos en n8n: nuevos-nodos.png

Evidencia en Google Sheets: evidencia-sheet-estudiante.png

evidencia en Google Sheets: evidencia-sheet-tutorias

Prueba exitosa en Telegram: evidencia-telegram.png
