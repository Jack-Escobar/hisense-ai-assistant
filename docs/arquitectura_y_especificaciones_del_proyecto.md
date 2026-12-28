# Especificación Técnica: Asistente de IA para Android TV (Hisense 65QD68SG)

> **Propósito de este documento:** Servir como especificación maestra de arquitectura, restricciones y contratos de datos para el desarrollo del proyecto en **Antigravity**.

---

## 1. Resumen del Proyecto
Construir un asistente de inteligencia artificial controlado por voz para un televisor **Hisense 65QD68SG** con **Android TV 12**. El asistente debe activarse mediante un botón libre del control remoto, capturar la instrucción de voz del usuario y ejecutarla de forma autónoma, incluyendo la apertura y navegación interna de aplicaciones estándar (YouTube, Spotify, etc.) y aplicaciones de terceros instaladas vía APK (como **Xuper**, **AK47Sports**, entre otras). **Netflix queda explícitamente fuera del alcance.**

---

## 2. Entorno y Restricciones de Hardware (CRÍTICO)

El código del cliente Android **debe optimizarse estrictamente** para las siguientes especificaciones reales del dispositivo objetivo:

| Parámetro | Valor Confirmado | Impacto en el Desarrollo |
| :--- | :--- | :--- |
| **Modelo** | Hisense `65QD68SG` | Pantalla 65", interfaz Leanback / D-Pad (sin pantalla táctil). |
| **Sistema Operativo** | Android TV 12 (API 31) | Requiere manejo correcto de permisos en tiempo de ejecución, `AccessibilityService` y restricciones de segundo plano. |
| **Memoria RAM** | **2 GB (Cuello de botella)** | La app en la TV debe ser **extremadamente ligera** (< 40-60 MB en reposo). Prohibido correr modelos de IA locales, cargar librerías pesadas o mantener imágenes en memoria. |
| **Almacenamiento Libre** | 15.2 GB | Espacio suficiente para APKs y caché temporal de audio (limpiar archivos de audio tras cada envío). |
| **Arquitectura CPU** | 64 bits (`arm64-v8a`) | Compilar preferentemente con soporte universal o `arm64-v8a` / `armeabi-v7a`. |
| **Conectividad** | **Cable Ethernet** | Baja latencia de red. Ideal para peticiones HTTP rápidas hacia el backend. |
| **Acceso y Permisos** | Modo Desarrollador + Depuración USB (ADB) + Servicios de Accesibilidad disponibles | Permite instalación directa vía ADB, inspección de vistas y otorgamiento de permisos avanzados por ADB si es necesario. |
| **Control Remoto** | Bluetooth con micrófono integrado y **1 botón libre** | El botón libre será el disparador principal (KeyEvent interceptado por `AccessibilityService`). |

---

## 3. Arquitectura del Sistema (Opción A: Híbrida Stateless)

Se adopta una arquitectura **Cliente Ligero (Android TV) + Backend Serverless (Vercel) + APIs Externas de IA**.

```text
[Control Remoto BT] --(Botón libre + Voz)--> [App Android TV (Kotlin)]
                                                    |
                                  (HTTPS POST: Audio + UI JSON + Apps + Historial)
                                                    v
                                         [Backend en Vercel (API)]
                                                    |
                                         (Audio Nativo / STT + LLM)
                                                    v
                                       [Proveedor IA (ej. Gemini Flash)]
                                                    |
                                       (JSON Estructurado con Acción)
                                                    v
                                         [Backend en Vercel (API)]
                                                    |
                                            (Respuesta JSON)
                                                    v
[Ejecución en TV: AccessibilityService / PackageManager / Intents / TTS]
```

### Principios de Diseño
1. **Backend Stateless (Sin Estado):** Vercel no mantiene sesiones en memoria ni WebSockets persistentes, ni puede conectarse por ADB a la TV. Por lo tanto, **el cliente Android TV es quien controla el bucle del agente** (envía el historial resumido de pasos en cada petición).
2. **Carga útil ligera (< 4.5 MB):** Vercel impone un límite de ~4.5 MB por petición HTTP. El audio debe grabarse comprimido en formato **M4A (AAC)** o **OGG** a 16 kHz mono (un comando de 10 segundos pesa < 100 KB).
3. **Baja Latencia:** Se recomienda usar **TypeScript/Node.js en Vercel** (arranque en frío más rápido que Python) junto con **Gemini 2.5 Flash** (soporta audio nativo directamente sin paso intermedio de STT, reduciendo la latencia total a ~1.5 - 3 segundos por paso). *Alternativa:* Groq (Whisper Large v3 Turbo + Llama 3.3).
4. **Descubrimiento Dinámico de Apps:** Nunca codificar listas fijas de `packageName` para apps de terceros (Xuper, AK47Sports, etc.), ya que sus paquetes cambian entre versiones. La TV obtiene la lista real usando `PackageManager` y la envía al backend solo cuando inicia una nueva instrucción.

---

## 4. Contrato de API (TV ↔ Vercel)

### Endpoint Principal: `POST /api/agent/step`
Recibe el estado actual de la TV (y opcionalmente el audio en el paso 1) y devuelve exactamente **una acción estructurada** para ejecutar.

#### Headers
* `Authorization: Bearer <API_SECRET_KEY>` (Seguridad básica para evitar uso no autorizado de la API en Vercel).
* `Content-Type: multipart/form-data` (en el paso 1 cuando incluye archivo de audio) o `application/json` (en pasos siguientes de navegación).

#### Payload de Entrada (JSON / Campos)
```json
{
  "session_id": "uuid-v4",
  "step_number": 1,
  "max_steps": 10,
  "user_goal": "Pon el partido de hoy en AK47Sports",
  "audio_base64": "<opcional, solo en step 1 si no se envía por multipart>",
  "audio_mime_type": "audio/mp4",
  "installed_apps": [
    { "name": "YouTube", "package": "com.google.android.youtube.tv" },
    { "name": "Xuper", "package": "com.ejemplo.xuper" },
    { "name": "AK47Sports", "package": "com.ejemplo.ak47sports" }
  ],
  "current_package": "com.google.android.tvlauncher",
  "ui_tree": [
    {
      "id": 1,
      "text": "Buscar",
      "desc": "Botón de búsqueda",
      "class": "Button",
      "clickable": true,
      "focusable": true,
      "focused": false,
      "bounds": [100, 50, 220, 110]
    }
  ],
  "history": [
    { "step": 1, "action": "OPEN_APP", "target": "com.ejemplo.ak47sports", "result": "ok" }
  ]
}
```

#### Respuesta del Backend (JSON Estricto)
```json
{
  "transcribed_goal": "Pon el partido de hoy en AK47Sports",
  "thought": "La app AK47Sports está abierta. Veo un anuncio con botón Cerrar (id: 4). Primero debo cerrarlo.",
  "action": {
    "type": "CLICK_NODE",
    "node_id": 4,
    "package_name": null,
    "text_input": null,
    "dpad_key": null,
    "uri": null,
    "wait_ms": 1500
  },
  "speak_to_user": null,
  "is_finished": false
}
```

### Catálogo de Acciones Soportadas (`action.type`)
1. `OPEN_APP`: Lanza la aplicación indicada en `package_name` usando `PackageManager.getLeanbackLaunchIntentForPackage()` (con fallback a `getLaunchIntentForPackage()`).
2. `OPEN_URI`: Abre un *deep link* directo (ej. búsqueda o video directo en YouTube).
3. `CLICK_NODE`: Hace clic en el nodo con `node_id` del último `ui_tree` enviado (usando `ACTION_CLICK` o enfocando + `DPAD_CENTER`).
4. `INPUT_TEXT`: Escribe `text_input` en el nodo editable (`node_id`) usando `ACTION_SET_TEXT` y luego envía `ENTER`.
5. `DPAD_KEY`: Envía una tecla de navegación (`UP`, `DOWN`, `LEFT`, `RIGHT`, `CENTER`, `BACK`, `HOME`, `MEDIA_PLAY_PAUSE`).
6. `VOLUME`: Ajusta el volumen (`VOLUME_UP`, `VOLUME_DOWN`, `MUTE`).
7. `WAIT`: Espera `wait_ms` milisegundos (útil mientras carga un stream o menú pesado) y vuelve a leer la pantalla.
8. `DONE`: Finaliza el bucle del agente. Opcionalmente lee `speak_to_user` usando el motor TTS (Text-to-Speech) de Android.
9. `ERROR`: Finaliza el bucle e informa al usuario mediante TTS o un Toast discreto.

---

## 5. Reglas Críticas del Agente IA (Prompt Engineering)

El *System Prompt* en el backend de Vercel debe incluir obligatoriamente estas reglas:

1. **Manejo de Anuncios y Popups (Apps de Terceros):** Apps como Xuper o AK47Sports muestran frecuentemente avisos de actualización, banners o anuncios. Si el `ui_tree` contiene textos como *"Cerrar"*, *"Omitir"*, *"Más tarde"*, *"Cancelar"*, *"Skip"* o `"X"`, la prioridad #1 del agente es cerrarlos (`CLICK_NODE` o `DPAD_KEY: BACK`) antes de continuar con el objetivo.
2. **Atajos Deterministas Primero:** Si el usuario pide abrir una app que está en `installed_apps`, usar siempre `OPEN_APP` en lugar de navegar por el launcher de Android TV. Si pide un video en YouTube, priorizar `OPEN_URI` si es posible.
3. **Límite de Pasos y Anti-Bucles:** Si el historial muestra que la misma acción falló 2 veces seguidas o no cambió la pantalla, el agente debe intentar una estrategia alternativa (por ejemplo, usar `DPAD_KEY` en lugar de `CLICK_NODE`, o presionar `BACK`).
4. **Optimización de `ui_tree` (en el cliente Android):** Para ahorrar tokens, RAM y tiempo de respuesta, el cliente Android **nunca** enviará el árbol XML completo. Solo debe serializar nodos visibles en pantalla que tengan `text`, `contentDescription`, o sean `clickable`/`focusable`/`editable`, asignándoles un `id` entero secuencial temporal (`1, 2, 3...`) mapeado en memoria en el cliente.