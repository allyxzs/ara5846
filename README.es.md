# 💫 ARA 5846 · Organizador · Cometas y Asteroides

[![CI](https://github.com/allyxzs/ara5846/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5846/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5846/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5846/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5846/)

## Acerca de
Agente local-first y trilingüe de cielo nocturno para **Cometas y Asteroides** en el rol de **Organizador**. **Función:** Planificador de búsqueda de cometa con binoculares. Organiza registros, equipos, listas y responsabilidades.

- 💫 Planificador de búsqueda de cometa con binoculares
- 💫 Cometas y Asteroides: mantén registros ordenados por grupo y fecha
- 💫 Registra lo que viste y revisa la sesión después
- 💫 Prepara linterna roja, ropa abrigada y tu lista

## Captura
![ARA 5846 screenshot](docs/screenshot.png)

## Demostración
![ARA 5846 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad, seguridad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Seguridad del cielo: nunca mires directo al Sol; observación solar solo con filtro solar certificado. Herramienta educativa, sin sustituir pronósticos oficiales ni orientación de observatorios.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5846.cr` with specs in `spec/ara5846_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
