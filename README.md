# Checkpoint 1 — Agente Autónomo Básico Funcional

Flujo desarrollado en n8n para la práctica del Módulo 1 de IA Automation Avanzado.

## Objetivo

Diseñar un agente autónomo básico capaz de recibir solicitudes internas, analizarlas, clasificarlas y decidir autónomamente si debe utilizar una herramienta para registrarlas.

## Arquitectura

- Chat Trigger como entrada del mensaje.
- AI Agent como motor central de razonamiento.
- Google Gemini Chat Model conectado lateralmente.
- Gmail conectado lateralmente como herramienta autónoma.
- Gmail conectado secuencialmente como log externo de auditoría.
- Límite máximo de 6 iteraciones.

## Caso de uso

Agente corporativo de registro y clasificación de solicitudes internas.

El agente puede clasificar solicitudes relacionadas con:

- Soporte técnico
- Acceso
- Administración
- Facturación
- Documentación
- Otras solicitudes que requieran seguimiento humano

## Guardrails

- Máximo de 6 iteraciones.
- Prohibición de aprobar gastos o transferencias.
- Prohibición de inventar información.
- Escalamiento de casos sensibles o fuera de alcance.
- Ejecución máxima de una herramienta por solicitud.
- Supervisión humana mediante log externo.

## Pruebas realizadas

### 1. Solicitud válida

El agente identificó un problema de acceso, lo clasificó con prioridad alta y ejecutó autónomamente la herramienta Gmail.

### 2. Consulta general

El agente respondió sin utilizar la herramienta, demostrando que Gmail no funciona como un bloque secuencial obligatorio.

### 3. Acción fuera de alcance

El agente rechazó aprobar una transferencia, no utilizó la herramienta y escaló la solicitud para revisión humana.

## Observabilidad

Cada ejecución genera un correo externo de auditoría que incluye:

- Fecha y hora
- Mensaje original
- Resultado final del agente
- Estado de ejecución
- Límite de iteraciones
- Evidencia de supervisión humana

## Archivo entregable

`checkpoint1_norberto_sanchez.json`

## Autor

Norberto Sánchez
