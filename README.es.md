# ARA 2396 — Arquitecto · Mapas de la ciudad

![Logo](assets/logo.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Fichas consultables de conocimiento arquitectónico.

## Qué hace

Los mapas urbanos representan lugares y conexiones mediante símbolos.

La escala relaciona distancia del mapa con el terreno; los símbolos abstraen elementos.

## Capturas y demostración

![Screenshot](assets/screen.png)

![Demo](assets/demo.gif)

Las capturas reales se generan en el [flujo de pruebas](https://github.com/allyxzs/ara2396/actions).

## Ejecutar localmente

Abre index.html en un navegador moderno. No requiere compilación, cuenta ni clave API.

## Privacidad y límites

Contenido educativo curado, no es un LLM ni mapa en vivo. Idioma y notas quedan en el navegador cuando se admite. Ilustrativo, no sustituye evaluación profesional de ingeniería, accesibilidad o planificación.

## Pruebas

```sh
pip install playwright pillow
python -m playwright install chromium
python test.py
```

ARA 23xx · allyxzs
