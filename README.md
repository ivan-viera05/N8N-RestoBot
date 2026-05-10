# 🍽️ N8N-RestoBot — Bot Inteligente para Restaurantes

Bot de WhatsApp desarrollado con **n8n** para la gestión automatizada de reservas en restaurantes. Integra GPT-4o, Google Sheets y Evolution API para ofrecer una experiencia de atención al cliente 24/7.

## ✨ Características

- 🤖 **Agente IA** basado en GPT-4o con memoria de conversación por sesión
- 📅 **Gestión de reservas completa** — consultar disponibilidad, reservar y cancelar
- 🍴 **Envío de carta/menú** automático vía imagen de WhatsApp
- 🛡️ **Filtro antisabotaje** — descarta mensajes propios y mensajes con más de 3 minutos de antigüedad
- 📊 **Google Sheets como backend** — mesas, reservas y cancelaciones en tiempo real
- 🔀 **Router de mensajes** con condiciones múltiples

## 🧱 Stack Tecnológico

| Tecnología | Uso |
|---|---|
| **n8n** | Motor de automatización del flujo |
| **OpenAI GPT-4o** | Agente conversacional con memoria |
| **Evolution API** | Integración con WhatsApp |
| **Google Sheets** | Gestión de mesas y reservas |
| **Docker** | Despliegue del entorno completo |

## 🚀 Arquitectura del Flujo

```
WhatsApp → Webhook → If (filtro antisabotaje)
                        ├── fromMe=true o msg viejo → (ignorar)
                        └── mensaje válido → AI Agent (GPT-4o + Memoria)
                                                    │
                                    ┌───────────────┼────────────────┐
                                    ▼               ▼                ▼
                             Enviar carta    Consultar mesas   Registrar/Cancelar
                             (HTTP imagen)  (Google Sheets)    (Google Sheets)
                                                    │
                                                    ▼
                                         HTTP Request → WhatsApp
```

## 🛠️ Herramientas del Agente

| Herramienta | Función |
|---|---|
| `enviar_carta_imagen` | Envía la imagen del menú al cliente |
| `Get row(s) in sheet` | Consulta mesas disponibles por fecha |
| `Append row in sheet` | Registra una nueva reserva |
| `cancelar_reserva` | Actualiza el estado de la reserva a "Cancelada" |

## 📊 Estructura de Google Sheets

### Hoja: `Mesas` (disponibilidad)
| ID | Capacidad | Estado |
|---|---|---|
| 1 | 2 personas | Disponible |

### Hoja: `Reservas`
| ID | Fecha | Hora | Nombre | Teléfono | Personas | Mesa | Plataforma | Estado |
|---|---|---|---|---|---|---|---|---|

## 📦 Cómo importar el flujo

1. Abrí tu instancia de **n8n**
2. Ir a **Workflows → Import from file**
3. Seleccioná el archivo `restobot_flow.json`
4. Configurá tus credenciales:
   - OpenAI API Key
   - Google Sheets OAuth2
   - Evolution API (URL + API Key)

## ⚙️ Variables a reemplazar

| Variable | Descripción |
|---|---|
| `Gym_Botardium` | Nombre de tu instancia en Evolution API |
| `evolution_api_secret` | API Key de Evolution API |
| `host.docker.internal:8080` | URL de tu Evolution API |
| URL imagen menú | Reemplazar en el nodo `HTTP Request` con tu carta |
| ID del Google Sheet | Reemplazar con tu spreadsheet de mesas/reservas |

## 🧠 Prompt del Agente

El agente actúa como **Host del restaurante** con las siguientes directrices:
- Solo pide datos (fecha, hora, personas) cuando el cliente confirma que quiere reservar
- Ofrece siempre 3 opciones: ver carta, reservar o cancelar reserva
- Responde con emojis adecuados 🍷 🍴 ✨
- Cancela reservas de forma empática

## 👤 Autor

**Ivan Viera** — [GitHub](https://github.com/IvanViera05) · [Portfolio](https://ivantechx.com)

---
*Flujo desarrollado como parte del proyecto FlowBotSIA — automatización inteligente para negocios.*
