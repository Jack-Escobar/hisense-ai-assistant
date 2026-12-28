# Plan de Desarrollo por Fases y Guía de Implementación

> **Instrucciones para Antigravity:** Seguir este plan de forma secuencial. No pasar a una fase sin verificar que la fase anterior compila, corre en el televisor Hisense `65QD68SG` (Android TV 12) y cumple sus criterios de aceptación.

---

## 1. Estructura de Carpetas del Monorepo

Se recomienda organizar el proyecto en dos directorios principales dentro del mismo repositorio:

```text
hisense-ai-assistant/
├── docs/
│   ├── 01_arquitectura_y_especificaciones.md
│   └── 02_plan_de_desarrollo_y_guias.md
├── vercel-backend/                  # Backend Serverless (Next.js / TypeScript)
│   ├── api/
│   │   └── agent/
│   │       └── step.ts              # Endpoint principal POST /api/agent/step
│   ├── lib/
│   │   ├── llm.ts                   # Cliente de Gemini Flash (o Groq) con JSON Schema
│   │   ├── prompts.ts               # System Prompt con reglas de TV y apps de terceros
│   │   └── types.ts                 # Interfaces TypeScript del contrato JSON
│   ├── package.json
│   ├── tsconfig.json
│   └── vercel.json
└── android-tv-client/               # App Nativa Ligera (Kotlin, MinSDK 28, TargetSDK 31+)
    ├── app/
    │   ├── src/main/
    │   │   ├── AndroidManifest.xml
    │   │   ├── res/
    │   │   │   └── xml/accessibility_service_config.xml
    │   │   └── java/com/tuusuario/tvassistant/
    │   │       ├── MainActivity.kt              # Pantalla mínima de estado y configuración (URL Vercel, API Key)
    │   │       ├── service/
    │   │       │   └── TvAgentAccessibilityService.kt  # Intercepta botón libre, lee UI y ejecuta acciones
    │   │       ├── audio/
    │   │       │   └── VoiceRecorder.kt         # Graba audio comprimido (M4A/AAC 16kHz mono)
    │   │       ├── ui/
    │   │       │   ├── OverlayIndicator.kt      # Indicador visual mínimo (Escuchando / Pensando)
    │   │       │   └── UiTreeExtractor.kt       # Convierte AccessibilityNodeInfo en JSON ligero
    │   │       ├── network/
    │   │       │   └── AgentApiClient.kt        # Cliente HTTP (OkHttp) hacia Vercel
    │   │       └── agent/
    │   │           └── AgentLoopController.kt   # Orquesta el bucle de pasos (máx. 10 pasos) + TTS
    │   └── build.gradle.kts
    └── settings.gradle.kts
```

---

## 2. Plan de Desarrollo por Fases

### Fase 0: Validación de Hardware y Entorno (Obligatoria antes de codificar el agente)
**Objetivo:** Confirmar los dos puntos críticos de hardware en la Hisense `65QD68SG`.
1. **Conexión ADB por red:** Conectar la PC a la TV vía ADB (`adb connect <IP_TV>:5555`) y verificar instalación de un APK de prueba.
2. **Prueba de fuego del botón libre y micrófono Bluetooth:**
   * Crear un `AccessibilityService` mínimo que registre en Logcat el `keyCode` exacto del botón libre del control remoto (`onKeyEvent`).
   * Verificar si al pulsar ese botón libre y llamar a `MediaRecorder` / `AudioRecord` (fuente `VOICE_RECOGNITION` o `MIC`), el micrófono Bluetooth del control captura voz correctamente.
   * *Plan B si el control solo activa el micrófono con su botón oficial:* Interceptar el botón oficial de asistente o conectar un micrófono USB económico a la TV.

**Criterio de aceptación:** Tenemos el `keyCode` exacto del botón libre y un archivo `.m4a` grabado con la voz del usuario desde el control remoto.

---

### Fase 1: Backend en Vercel + MVP de Comandos Directos
**Objetivo:** Lograr el flujo completo de extremo a extremo: *Pulsar botón → Hablar → Abrir app o controlar volumen*.
1. **En `vercel-backend/`:**
   * Implementar `POST /api/agent/step` protegido con `Bearer Token`.
   * Integrar **Gemini 2.5 Flash** (usando `@google/genai` con `responseMimeType: "application/json"` y esquema estricto) recibiendo el audio directamente + la lista `installed_apps`.
   * Desplegar en Vercel y probar con `curl` o Postman.
2. **En `android-tv-client/`:**
   * Implementar `VoiceRecorder.kt` (graba mientras se mantiene pulsado el botón, o modo *toggle*: pulsar para iniciar, pulsar para detener, con tope máximo de 12 segundos).
   * Implementar `OverlayIndicator.kt` (un pequeño punto o píldora flotante discreta en una esquina: Rojo = Escuchando, Azul = Pensando, Verde = Ejecutando).
   * Implementar escaneo dinámico de apps con `PackageManager` (filtrando apps con intent de lanzamiento Leanback o estándar).
   * Ejecutar acciones `OPEN_APP`, `VOLUME`, `DPAD_KEY` y `DONE`.

**Criterio de aceptación:** Al pulsar el botón libre y decir *"Abre AK47Sports"* o *"Abre Xuper"* o *"Sube el volumen"*, la TV ejecuta la acción en menos de 4 segundos.

---

### Fase 2: Extractor de Pantalla (`UiTreeExtractor`) y Agente de Navegación
**Objetivo:** Permitir que el asistente entre a apps de terceros (Xuper, AK47Sports, YouTube) y navegue por sus menús de forma autónoma.
1. Implementar `UiTreeExtractor.kt`:
   * Recorrer `rootInActiveWindow` de forma recursiva.
   * Descartar contenedores vacíos sin texto ni interacción.
   * Guardar un `Map<Int, AccessibilityNodeInfo>` temporal en memoria para el paso actual (liberar/reciclar nodos al terminar cada paso para no fugar RAM).
   * Limitar la salida a un máximo de ~80 nodos relevantes para mantener el JSON rápido y ligero.
2. Implementar `AgentLoopController.kt`:
   * Bucle `while (!isFinished && step < maxSteps)` con `delay(wait_ms)` entre pasos para dar tiempo a que la app objetivo cargue su nueva pantalla.
   * Implementar `CLICK_NODE` (intentar `performAction(ACTION_CLICK)` en el nodo o en su padre clickeable; si falla, intentar enfoque + `DPAD_CENTER`).
   * Implementar `INPUT_TEXT` (usar `ACTION_SET_TEXT` con `Bundle` en campos `EditText`).
3. Actualizar `prompts.ts` en Vercel con las reglas de cierre automático de anuncios/popups y recuperación ante errores.

**Criterio de aceptación:** Al decir *"Abre YouTube y busca música relajante"* o *"Entra a Xuper y cierra cualquier anuncio"*, el agente realiza múltiples pasos consecutivos hasta cumplir la orden.

---

### Fase 3: Pulido, Estabilidad en 2 GB de RAM y Feedback por Voz
**Objetivo:** Hacer el asistente cómodo y estable para uso diario.
1. **Text-to-Speech (TTS):** Integrar `android.speech.tts.TextToSpeech` en español para que el asistente responda brevemente cuando `speak_to_user` no sea nulo (ej. *"No encontré ese partido en pantalla"*).
2. **Botón de cancelación de emergencia:** Si el usuario pulsa `BACK` mientras el agente está en medio de un bucle, cancelar inmediatamente las peticiones HTTP y detener el bucle.
3. **Optimización de memoria y ciclo de vida:**
   * Eliminar archivos temporales `.m4a` inmediatamente después de enviarlos.
   * Configurar `android:largeHeap="false"` y evitar librerías pesadas (usar `OkHttp` + `org.json` o `Kotlinx Serialization` en lugar de frameworks pesados).
   * Verificar que el `AccessibilityService` se recupere limpiamente al encender la TV desde modo reposo (*standby*).

---

## 3. Notas Técnicas Importantes para Android TV 12

* **Permisos en `AndroidManifest.xml`:**
  * `INTERNET`, `RECORD_AUDIO`, `SYSTEM_ALERT_WINDOW` (para el indicador flotante), `QUERY_ALL_PACKAGES` (esencial en Android 11+ para poder listar apps de terceros como Xuper y AK47Sports vía `PackageManager`).
* **Configuración de `accessibility_service_config.xml`:**
  * Debe incluir `android:canRetrieveWindowContent="true"`, `android:canRequestFilterKeyEvents="true"` (obligatorio para interceptar el botón libre del control remoto) y `android:accessibilityFlags="flagRequestFilterKeyEvents|flagReportViewIds|flagRetrieveInteractiveWindows"`.
* **Atajos por ADB para desarrollo rápido:**
  * Si el sistema restringe algún permiso desde la interfaz de TV, se puede otorgar directamente desde la PC:
    * `adb shell pm grant <package> android.permission.RECORD_AUDIO`
    * `adb shell appops set <package> SYSTEM_ALERT_WINDOW allow`