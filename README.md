# ConversIA 💬📝

> **De formularios interminables a una conversación natural.**

ConversIA es una herramienta *open source* que lee los campos de cualquier formulario web, te los pregunta en lenguaje natural agrupados en orden lógico y los rellena por ti — sin comprometer tu privacidad.

Nacida en el reto **Pesadill_IA antes de Navidad** de la Comunidad IAGil (233Academy) por **Nacho García** y **Lorenzo Flores**.

---

## ✨ Qué la hace diferente

- **Charlas, no peleas con el teclado:** Responde *"12 de marzo del 85"* y ConversIA lo convierte al formato exacto del campo.
- **Privacidad por diseño (bóveda local):** Tus datos previsibles (nombre, DNI, dirección, perfiles como *"yo"* o *"mi hijo"*) viven cifrados en tu dispositivo (`WebCrypto AES-GCM`). Nunca se envían al LLM: a la nube solo viajan las etiquetas de los campos y la respuesta que escribes en ese momento.
- **IA para conversar, código para validar:** La validación de DNI/NIE, IBAN, código postal o fechas se hace con código determinista, sin alucinaciones.
- **Tú tienes la última palabra:** Antes de escribir nada muestra un resumen para confirmar, y el botón de **Enviar** siempre lo pulsas tú.

## 🏗️ Arquitectura

Un monorepo en TypeScript (`pnpm` + `Turborepo`) con un núcleo común reutilizable:

- `packages/` — Núcleo (`core`), escritura en el DOM (`filler`), bóveda cifrada (`vault`), validadores (`validators`), cliente LLM (`llm-client`) y componentes de chat (`ui-chat`).
- `apps/extension` — Extensión para Chrome/Firefox con WXT (Manifest V3) y React.
- `apps/mobile` — App móvil con Expo (Fase 2).
- `apps/api` — Proxy ligero con Hono desplegado en Railway, con opción de usar tu propia clave (BYOK) y límites de uso.

Detalle completo en [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md).

## 🗺️ Hoja de ruta

- [ ] **Fase 1:** Extensión de Chrome + corpus de 20 formularios reales (sedes electrónicas, portales de citas, tiendas).
- [ ] **Fase 2:** Compatibilidad con Firefox y app móvil (Expo) con navegador integrado.
- [ ] **Fase 3:** Voz (dictado y lectura), sincronización cifrada y OCR de formularios en papel/PDF.

## 📄 Licencia

GNU 3.0 
