# Arquitectura de ConversIA

ConversIA convierte cualquier formulario web en una conversación: lee los campos, los pregunta en lenguaje natural, rellena el formulario y recuerda los datos previsibles (nombre, DNI, fecha de nacimiento, dirección) para no volver a preguntarlos.

> Documento vivo con el diagrama: [ConversIA: arquitectura y plan](https://claude.ai/artifact/3pSebiKp3swG5KUL7MihVW). Este fichero es su copia en el repositorio.

## Decisiones

| Decisión | Elección | Motivo |
| --- | --- | --- |
| Inteligencia | LLM en la nube vía API | Mejor comprensión del español y de formularios raros |
| Código | Un núcleo en TypeScript compartido | La misma lógica en extensión y móvil |
| Datos personales | Bóveda cifrada en el dispositivo | Los datos guardados nunca salen hacia el LLM |
| Envío del formulario | Siempre lo pulsa el usuario | Evita envíos erróneos e irreversibles |
| Primer cliente | Extensión de Chrome | El más rápido de probar y donde más formularios se rellenan |

## Piezas del sistema

Tres capas: clientes, un núcleo que trabaja en local y la nube solo para el LLM.

```
 Extensión Chrome/Firefox      App móvil (Expo, WebView)      Voz (opcional)
            \                         |                          /
  ┌────────────────── Núcleo compartido en TypeScript (local) ──────────────────┐
  │  Lector ──► Clasificador ──► Motor de conversación ──► Rellenador            │
  │                                     │                                        │
  │                                Validadores (DNI/NIE, IBAN, CP, fechas)       │
  └──────────────────────────────────────────────────────────────────────────────┘
         │ lee y guarda en local                 │ solo etiquetas y respuesta actual
  Bóveda cifrada (dispositivo)           Proxy (Hono en Railway) ◄──► LLM (Claude)
```

- **Lector:** saca cada campo con etiqueta, tipo, obligatoriedad, opciones y formato (`label`, `aria-*`, `placeholder`, `autocomplete`).
- **Clasificador:** decide qué dato pide cada campo; reglas primero, LLM solo para lo dudoso.
- **Motor de conversación:** agrupa, pregunta, interpreta respuestas libres ("12 de marzo del 85") y confirma con un resumen.
- **Validadores:** código determinista para DNI/NIE, IBAN, CP, teléfonos y fechas.
- **Rellenador:** escribe en el DOM lanzando los eventos que esperan React/Angular. Nunca envía.
- **Bóveda:** WebCrypto AES-GCM, perfiles ("yo", "mi hijo"), consentimiento por categoría, exportar y borrar (RGPD).
- **Proxy:** guarda la clave de la API, limita el uso y permite cambiar de modelo sin publicar versión.

## Requisitos de diseño desde la fase 1

Condicionan el núcleo desde el primer día; añadirlos después obligaría a rehacerlo.

| Requisito | Qué implica | Piezas afectadas |
| --- | --- | --- |
| Formularios "hostiles" | El lector entra en iframes y Shadow DOM, y entiende selectores encadenados (Municipio no se carga hasta elegir Provincia) y calendarios hechos en JavaScript. Tras escribir un campo padre, el rellenador espera de forma reactiva (`MutationObserver` con tiempo límite) y el lector vuelve a escanear solo esa parte del DOM. | `core` (lector), `filler` |
| Paso a paso visual | Mientras el chat pregunta, la página hace scroll suave hasta el campo o grupo en juego y lo ilumina; el resaltado avanza con la conversación. | `filler`, `apps/extension`, `ui-chat` |
| "Casi sin preguntas" | Si la bóveda cubre la mayoría de campos, se ofrece **"Prerrellenar todo lo que sé"** y el chat solo se activa para los dos o tres campos que faltan. | `core` (motor), `ui-chat` |
| Clave propia y límites de uso | Al ser código abierto, el proxy admite *Bring Your Own Key* (BYOK) y aplica un límite de peticiones por IP y por dispositivo. Quien lo autoaloje pone su clave en una variable de entorno. | `apps/api`, `llm-client` |
| Plantillas de texto libre | La bóveda guarda fragmentos reutilizables con alias para campos como "Motivo de la consulta", "Observaciones" o "Descripción del puesto", y el chat los ofrece cuando reconoce un campo parecido. | `vault`, `core` (clasificador) |

## Flujo de una conversación

1. **Detectar** los campos (incluidos iframes y Shadow DOM).
2. **Clasificar** cada campo; lo dudoso va al LLM solo con las etiquetas.
3. **Prerrellenar** en local lo que ya sabe la bóveda (botón "Prerrellenar todo lo que sé").
4. **Preguntar** solo lo que falta, agrupado, resaltando en la página el campo en juego.
5. **Interpretar y validar** cada respuesta; si falla, repreguntar.
6. **Rellenar** y, si un campo padre cambia el formulario, esperar y re-escanear esa parte.
7. **Confirmar** con un resumen, ofrecer guardar datos y plantillas nuevas. El usuario pulsa Enviar.

## LLM en la nube y privacidad

- Al LLM solo viajan etiquetas y opciones de los campos, el título de la página y la respuesta que el usuario escribe en ese momento. Nunca el contenido de la bóveda.
- Validaciones y datos sensibles se resuelven con código determinista, no con el LLM.
- Un modelo rápido para clasificar y redactar; uno más capaz solo para formularios complejos. Respuestas en JSON estructurado.
- Proxy con BYOK y límites por IP/dispositivo para controlar el coste en un proyecto abierto a la comunidad.

## Stack y estructura del repositorio

| Pieza | Tecnología |
| --- | --- |
| Núcleo | TypeScript sin dependencias de navegador en la lógica |
| Extensión | WXT (Manifest V3) + React en el panel lateral |
| App móvil | Expo (React Native) con WebView que inyecta el núcleo |
| Bóveda | WebCrypto AES-GCM; en móvil, clave en el llavero del sistema |
| Backend | Node + Hono en Railway |
| Pruebas | Vitest (núcleo) y Playwright con un corpus de formularios reales |

```
conversia/
  packages/
    core/          # tipos de campo, lector, clasificador, motor de conversación
    filler/        # escritura en el DOM, esperas reactivas, resaltado
    vault/         # bóveda cifrada, perfiles, plantillas de texto libre
    validators/    # DNI/NIE, IBAN, CP, teléfonos, fechas
    llm-client/    # cliente del proxy (o BYOK) y esquemas JSON
    ui-chat/       # componentes de chat compartidos (React)
  apps/
    extension/     # WXT: content script, panel lateral, service worker
    mobile/        # Expo: navegador integrado, compartir URL
    api/           # proxy LLM (Hono): BYOK y rate limit
  testing/
    forms-corpus/  # copias HTML de formularios reales
    e2e/           # Playwright
```

## Fases

1. **Fase 1, extensión de Chrome:** núcleo, validadores, bóveda con plantillas, proxy con BYOK y límites, panel lateral con chat, resaltado de campos y "Prerrellenar todo lo que sé".
   - Hito: 20 formularios reales del corpus rellenados de principio a fin, con al menos un 90 % de campos bien clasificados (incluidos selectores encadenados Provincia → Municipio).
2. **Fase 2, Firefox y móvil:** misma extensión para Firefox; app Expo con navegador integrado y "compartir URL".
   - Hito: el mismo corpus pasa en Firefox y en el WebView de Android.
3. **Fase 3, extras:** voz, sincronización cifrada, OCR de formularios en papel/PDF y Autofill de Android.

## Preguntas abiertas

- ¿Cuentas de usuario desde la fase 1 o solo con la sincronización?
- ¿Qué 20 formularios forman el corpus inicial?
- ¿Límites concretos del proxy compartido (peticiones por día y dispositivo)?
