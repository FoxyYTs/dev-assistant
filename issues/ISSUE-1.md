# Issue #1: Validar OPENAI_API_KEY en .env antes de ejecutar /ingest

## Metadata

- **Fecha:** 2026-09-10
- **Prioridad:** high
- **Etiquetas:** bug
- **Estado:** abierto

## Descripción

## Descripción

El comando `/ingest` falla cuando el archivo `.env` contiene un valor placeholder en la variable `OPENAI_API_KEY` (ej: `OPENAI_API_KEY=your_api_key_here` o similar). El error ocurre en tiempo de ejecución, sin un mensaje claro para el usuario.

## Comportamiento actual

Al ejecutar `/ingest` con una `OPENAI_API_KEY` inválida o placeholder, el proceso falla —probablemente con un error de autenticación de la API de OpenAI— sin indicar al usuario que la causa raíz es una clave no configurada correctamente.

## Comportamiento esperado

Antes de intentar cualquier llamada a la API, el sistema debería:

1. Verificar que `OPENAI_API_KEY` existe en el entorno.
2. Comprobar que su valor no es un placeholder conocido (ej: cadenas como `your_api_key_here`, `sk-...`, vacío, etc.).
3. Mostrar un mensaje de error claro y abortar con gracia si la validación falla.

## Pasos para reproducir

1. Colocar un valor placeholder en `.env`: `OPENAI_API_KEY=your_api_key_here`
2. Ejecutar el comando `/ingest`
3. Observar el fallo sin mensaje descriptivo

## Propuesta de solución

Agregar una función de validación temprana (fail-fast) al inicio del flujo de `/ingest` que revise el valor de `OPENAI_API_KEY` antes de instanciar cualquier cliente de OpenAI. Considerar también validar el formato básico de la clave (prefijo `sk-`).

---

*Issue creado automáticamente por DevAssistant*
