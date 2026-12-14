# Formatos de mensajes de WhatsApp con Meta

Este documento describe los formatos que procesa y envía esta versión modificada de Chatwoot. Se centra en mensajes entrantes y salientes, especialmente en respuestas a botones, respuestas rápidas y listas.

La rama revisada parte de Chatwoot 4.20.1 y contiene el cambio `8a5af8c386` (`feat(whatsapp): implement whatsapp interactive message handling and validation`).

## Entrada: Meta → Chatwoot

Meta envía mensajes en el webhook de WhatsApp dentro de `entry[].changes[].value.messages[]`. Chatwoot procesa los tipos siguientes.

### Respuesta a botón interactivo

Meta la representa como un mensaje `interactive` cuyo subtipo es `button_reply`:

```json
{
  "type": "interactive",
  "interactive": {
    "type": "button_reply",
    "button_reply": {
      "id": "btn_support_sales",
      "title": "Hablar con ventas"
    }
  }
}
```

Chatwoot guarda el título como contenido del mensaje y conserva la selección en `content_attributes.whatsapp_reply`:

```json
{
  "content": "Hablar con ventas",
  "content_attributes": {
    "whatsapp_reply": {
      "source_type": "button_reply",
      "id": "btn_support_sales",
      "title": "Hablar con ventas"
    }
  }
}
```

### Respuesta a una fila de lista

Meta usa el subtipo `list_reply`. La descripción se conserva si está presente:

```json
{
  "type": "interactive",
  "interactive": {
    "type": "list_reply",
    "list_reply": {
      "id": "opcion_buceo_manana",
      "title": "Turno mañana",
      "description": "Salida 08:30 hs"
    }
  }
}
```

En Chatwoot queda normalizada así:

```json
{
  "content": "Turno mañana",
  "content_attributes": {
    "whatsapp_reply": {
      "source_type": "list_reply",
      "id": "opcion_buceo_manana",
      "title": "Turno mañana",
      "description": "Salida 08:30 hs"
    }
  }
}
```

### Respuesta rápida de un botón de plantilla

Las respuestas a botones de plantillas de WhatsApp llegan con otro formato: el tipo exterior es `button`, no `interactive`.

```json
{
  "type": "button",
  "button": {
    "text": "Confirmar turno",
    "payload": "confirm_appointment_yes"
  }
}
```

Chatwoot conserva el texto y el payload:

```json
{
  "content": "Confirmar turno",
  "content_attributes": {
    "whatsapp_reply": {
      "source_type": "template_button",
      "text": "Confirmar turno",
      "payload": "confirm_appointment_yes"
    }
  }
}
```

Los campos que Meta no envíe se omiten de `whatsapp_reply`.

### Mensaje entrante de texto

Los mensajes de texto siguen el formato habitual de Meta y no reciben el atributo `whatsapp_reply`:

```json
{
  "type": "text",
  "text": {
    "body": "Hola, necesito ayuda"
  }
}
```

En Chatwoot, el texto se guarda en `content`. Para los mensajes normales no se añade `content_attributes.whatsapp_reply`.

### Dónde recibe la integración el mensaje normalizado

El endpoint de webhook de Meta en Chatwoot responde `200 OK` y encola el procesamiento; no devuelve el mensaje normalizado en el cuerpo HTTP. La integración puede obtenerlo mediante:

- La API de mensajes de la conversación: el objeto incluye `content` y `content_attributes`.
- El webhook de eventos de Chatwoot `message_created`: el payload también incluye `content_attributes`.

Para identificar la opción elegida, leer `content_attributes.whatsapp_reply` y usar `source_type` para distinguir `button_reply`, `list_reply` y `template_button`.

## Salida: Chatwoot → Meta

### Enviar una lista interactiva personalizada

Para enviar un formato interactivo personalizado, agregar el objeto de Meta bajo `content_attributes.whatsapp_interactive` al mensaje saliente de Chatwoot:

```json
{
  "content": "Elegí un horario disponible:",
  "content_type": "text",
  "content_attributes": {
    "whatsapp_interactive": {
      "type": "list",
      "body": {
        "text": "Elegí un horario disponible:"
      },
      "action": {
        "button": "Ver horarios",
        "sections": [
          {
            "title": "Mañana",
            "rows": [
              {
                "id": "opcion_buceo_manana",
                "title": "Turno mañana",
                "description": "Salida 08:30 hs"
              }
            ]
          }
        ]
      }
    }
  }
}
```

El proveedor de WhatsApp Cloud envía a Meta un payload con esta forma:

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "+5491112345678",
  "type": "interactive",
  "interactive": {
    "type": "list",
    "body": {
      "text": "Elegí un horario disponible:"
    },
    "action": {
      "button": "Ver horarios",
      "sections": [
        {
          "title": "Mañana",
          "rows": [
            {
              "id": "opcion_buceo_manana",
              "title": "Turno mañana",
              "description": "Salida 08:30 hs"
            }
          ]
        }
      ]
    }
  }
}
```

Chatwoot pasa `whatsapp_interactive` a Meta tal como se proporciona. La validación local comprueba que sea un objeto y que las listas tengan `action.sections` como array no vacío. No valida todos los campos del esquema de Meta; el payload debe tener una estructura válida para WhatsApp Cloud API.

Si se está respondiendo a un mensaje y el mensaje de Chatwoot tiene `content_attributes.in_reply_to_external_id`, el proveedor agrega `context.message_id` al payload saliente.

### Formato existente de `input_select`

Chatwoot también mantiene el formato previo basado en `content_type: "input_select"` y `content_attributes.items`. El proveedor lo convierte a un mensaje interactivo de Meta:

- Hasta 3 opciones sin descripción: `interactive.type` es `button`.
- Más de 3 opciones, o al menos una opción con descripción: `interactive.type` es `list`.

Ejemplo de entrada a Chatwoot:

```json
{
  "content": "Elegí una opción:",
  "content_type": "input_select",
  "content_attributes": {
    "items": [
      { "title": "Opción A", "value": "opcion_a" },
      { "title": "Opción B", "value": "opcion_b" }
    ]
  }
}
```

Con esas dos opciones y sin descripciones, Meta recibe un interactivo de botones. Si se agrega una descripción o hay más de tres opciones, Chatwoot genera una lista. Este camino transforma `items`; `whatsapp_interactive`, en cambio, permite proporcionar directamente el objeto interactivo que recibirá Meta.

## ¿Cambió el envío normal?

El envío normal de texto no cambió. Chatwoot continúa enviando a Meta `type: "text"` con `text.body`. La ruta de adjuntos también se mantiene.

El cambio agrega una nueva prioridad al elegir cómo enviar: si el mensaje tiene `content_attributes.whatsapp_interactive`, se envía como interactivo antes de evaluar adjuntos, `input_select` o texto normal. Las plantillas continúan usando su ruta de envío separada.

Cuando Meta acepta el envío, el proveedor de Chatwoot extrae `messages[0].id` de la respuesta de Meta. El código no devuelve al cliente el cuerpo completo de respuesta de Meta.

## Archivos de referencia

- `app/services/whatsapp/incoming_message_base_service.rb`: normaliza respuestas entrantes en `content_attributes.whatsapp_reply`.
- `app/services/whatsapp/providers/whatsapp_cloud_service.rb`: decide la ruta de salida y envía `whatsapp_interactive`.
- `app/services/whatsapp/providers/base_service.rb`: genera botones/listas desde `input_select` y procesa la respuesta de Meta.
- `app/models/concerns/content_attribute_validator.rb`: validación de `whatsapp_interactive`.
- `app/views/api/v1/models/_message.json.jbuilder`: campos del mensaje que expone la API de Chatwoot.
- `app/listeners/webhook_listener.rb`: payload del evento `message_created`.
