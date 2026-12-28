# Hisense AI Assistant — Asistente de IA por Voz para Android TV

Asistente de inteligencia artificial controlado por voz diseñado para el televisor **Hisense `65QD68SG`** con **Android TV 12**. Se activa mediante un botón libre del control remoto Bluetooth, captura la instrucción de voz del usuario y la ejecuta de forma autónoma, incluyendo la apertura y navegación interna de aplicaciones estándar (YouTube, Spotify, etc.) y aplicaciones de terceros instaladas vía APK (como **Xuper**, **AK47Sports**, entre otras).

> **Nota de alcance:** Netflix queda explícitamente fuera del alcance del proyecto.

---

## Entorno y Restricciones de Hardware

El cliente Android está diseñado bajo restricciones estrictas para operar con fluidez en el hardware real del dispositivo objetivo:

| Parámetro | Valor Confirmado | Impacto en el Desarrollo |
| :--- | :--- | :--- |
| **Modelo** | Hisense `65QD68SG` | Pantalla 65", interfaz Leanback / D-Pad (sin pantalla táctil). |
| **Sistema Operativo** | Android TV 12 (API 31) | Manejo de permisos en tiempo de ejecución, `AccessibilityService` y restricciones en segundo plano. |
| **Memoria RAM** | **2 GB (Cuello de botella)** | La app debe ser ultraligera (< 40–60 MB en reposo). Sin modelos de IA locales ni librerías pesadas. |
| **Almacenamiento Libre** | 15.2 GB | Suficiente para APKs y audio temporal (eliminar tras cada envío). |
| **Arquitectura CPU** | 64 bits (`arm64-v8a`) | Compilar con soporte `arm64-v8a` / `armeabi-v7a` o universal. |
| **Conectividad** | **Cable Ethernet** | Baja latencia para peticiones HTTP hacia el backend serverless. |
| **Acceso y Permisos** | Modo Desarrollador + Depuración USB (ADB) + Accesibilidad | Instalación directa vía ADB, inspección de vistas y permisos avanzados. |
| **Control Remoto** | Bluetooth con micrófono integrado y **1 botón libre** | El botón libre actúa como disparador principal (`onKeyEvent` en `AccessibilityService`). |

---

## Arquitectura del Sistema (Híbrida Stateless)

Se utiliza una arquitectura **Cliente Ligero (Android TV / Kotlin) + Backend Serverless (Vercel / TypeScript) + API Externa de IA (Gemini 2.5 Flash)**:

```text
[Control Remoto BT] --(Botón libre + Voz)--> [App Android TV (Kotlin)]
                                                    |
                                  (HTTPS POST: Audio + UI JSON + Apps + Historial)
                                                    v
                                         [Backend en Vercel (API)]
                                                    |
                                         (Audio Nativo / STT + LLM)
                                                    v
                                       [Proveedor IA (Gemini 2.5 Flash)]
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
- **Backend Stateless:** Vercel no mantiene sesiones en memoria ni WebSockets persistentes. El cliente Android TV controla el bucle del agente y envía el historial resumido en cada petición.
- **Carga útil ligera (< 4.5 MB):** El audio se graba comprimido en **M4A (AAC)** u **OGG** a 16 kHz mono (< 100 KB para 10 segundos) para cumplir con el límite de payload de Vercel.
- **Baja latencia:** Backend en TypeScript/Node.js con **Gemini 2.5 Flash** (soporte nativo de audio sin paso intermedio de STT). Alternativa considerada: Groq (Whisper Large v3 Turbo + Llama 3.3).
- **Descubrimiento dinámico de apps:** La TV consulta las aplicaciones instaladas mediante `PackageManager` y las envía al iniciar una instrucción, evitando `packageName` fijos para apps de terceros.
- **Optimización de `ui_tree`:** Solo se serializan nodos visibles con `text`, `contentDescription`, o capacidad interactiva (`clickable`, `focusable`, `editable`), con IDs enteros secuenciales temporales y tope de ~80 nodos.

---

## Estructura del Repositorio

```text
hisense-ai-assistant/
├── docs/
│   ├── arquitectura_y_especificaciones_del_proyecto.md
│   └── plan_de_desarrollo_y_gu_a_para_antigravity.md
├── vercel-backend/                          # Backend Serverless (TypeScript / Node.js)
│   ├── api/
│   │   └── agent/                           # Endpoint POST /api/agent/step
│   └── lib/                                 # Cliente LLM, System Prompt y tipos TypeScript
└── android-tv-client/                       # App Nativa Ligera (Kotlin, MinSDK 28, TargetSDK 31+)
    └── app/src/main/
        ├── res/xml/                         # Configuración de AccessibilityService
        └── java/com/jackescobar/tvassistant/
            ├── service/                     # TvAgentAccessibilityService
            ├── audio/                       # VoiceRecorder (M4A/AAC 16 kHz mono)
            ├── ui/                          # OverlayIndicator y UiTreeExtractor
            ├── network/                     # AgentApiClient (OkHttp)
            └── agent/                       # AgentLoopController + TTS
```

---

## Contrato de API y Acciones Soportadas

### Endpoint Principal: `POST /api/agent/step`
- **Autenticación:** `Authorization: Bearer <API_SECRET_KEY>`
- **Entrada:** `multipart/form-data` (paso 1 con archivo de audio) o `application/json` (pasos de navegación con `session_id`, `step_number`, `max_steps`, `installed_apps`, `current_package`, `ui_tree` y `history`).
- **Salida (JSON estricto):** `transcribed_goal`, `thought`, `action`, `speak_to_user` e `is_finished`.

### Catálogo de Acciones (`action.type`)
| Acción | Descripción |
| :--- | :--- |
| `OPEN_APP` | Lanza una app por `package_name` (Leanback intent con fallback estándar). |
| `OPEN_URI` | Abre un *deep link* directo (por ejemplo, búsqueda o video en YouTube). |
| `CLICK_NODE` | Hace clic en el nodo `node_id` del último `ui_tree` (`ACTION_CLICK` o enfoque + `DPAD_CENTER`). |
| `INPUT_TEXT` | Escribe `text_input` en un nodo editable (`ACTION_SET_TEXT`) y envía `ENTER`. |
| `DPAD_KEY` | Envía una tecla de navegación (`UP`, `DOWN`, `LEFT`, `RIGHT`, `CENTER`, `BACK`, `HOME`, `MEDIA_PLAY_PAUSE`). |
| `VOLUME` | Controla el volumen (`VOLUME_UP`, `VOLUME_DOWN`, `MUTE`). |
| `WAIT` | Espera `wait_ms` milisegundos y vuelve a inspeccionar la pantalla. |
| `DONE` | Finaliza el bucle del agente y opcionalmente habla `speak_to_user` vía TTS. |
| `ERROR` | Finaliza el bucle e informa el error mediante TTS o Toast. |

---

## Roadmap / Fases de Desarrollo

- [ ] **Fase 0 — Validación de Hardware y Entorno:** Conexión ADB por red a la TV, identificación del `keyCode` exacto del botón libre (`AccessibilityService`) y validación de captura de voz `.m4a` desde el micrófono Bluetooth del control remoto.
- [ ] **Fase 1 — Backend en Vercel + MVP de Comandos Directos:** Endpoint `POST /api/agent/step` con Gemini 2.5 Flash, `VoiceRecorder`, `OverlayIndicator`, escaneo dinámico de apps y ejecución de `OPEN_APP`, `VOLUME`, `DPAD_KEY` y `DONE`.
- [ ] **Fase 2 — Extractor de Pantalla (`UiTreeExtractor`) y Agente de Navegación:** Bucle autónomo multi-paso, `CLICK_NODE`, `INPUT_TEXT` y reglas anti-anuncios/popups para apps de terceros.
- [ ] **Fase 3 — Pulido, Estabilidad en 2 GB de RAM y Feedback por Voz:** Integración de TTS en español, cancelación de emergencia con `BACK`, limpieza inmediata de audio temporal y recuperación tras modo reposo.

---

## Documentación

- [Arquitectura y Especificaciones del Proyecto](docs/arquitectura_y_especificaciones_del_proyecto.md)
- [Plan de Desarrollo y Guía para Antigravity](docs/plan_de_desarrollo_y_gu_a_para_antigravity.md)
