# 🧺 ARA 6120 · Planificador · Picnic y Parque

[![CI](https://github.com/allyxzs/ara6120/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6120/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara6120/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara6120/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara6120/)

## Acerca de
Agente local-first y trilingüe de ocio para **Picnic y Parque** en el rol de **Planificador**. **Función:** Picnics con menú y lugar. Planifica fechas, tareas, presupuesto y recordatorios de tu tiempo libre.

- 🧺 Picnics con menú y lugar
- 🧺 Picnic y Parque: define la fecha objetivo y trabaja hacia atrás
- 🧺 Revisa antes el clima, horarios y reglas locales
- 🧺 Deja espacio en el plan para descanso y sorpresas

## Captura
![ARA 6120 screenshot](docs/screenshot.png)

## Demostración
![ARA 6120 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador: los datos de viaje, ubicación, fotos y familia nunca salen de este dispositivo.

## Privacidad y límites
Privado por diseño: los datos de viaje, ubicación, fotos y familia nunca salen de este dispositivo. Sin cuentas y sin rastreo: todo se guarda solo en tu navegador (localStorage). Herramienta educativa de ocio: revisa siempre pronósticos oficiales de clima y marea, reglas del parque y orientación de seguridad antes de ir, y respeta las reglas locales y la naturaleza.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara6120.cr` with specs in `spec/ara6120_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
