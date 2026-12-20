# ARA 3158 · Planificador de kits

![ARA 3158](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Calcular kits completos con los componentes disponibles e identificar cuellos de botella.

El `agent.py` original de la primera versión de este repositorio se **mantuvo sin cambios**; este complemento añade la interfaz web, READMEs trilingües separados, changelog, licencia, banner y pruebas de la interfaz.

## Interfaz web

Abre `index.html` en el navegador (o el sitio de GitHub Pages cuando se publique). Edita las filas, pulsa **Calcular** y lee las decisiones. Las filas y la preferencia de idioma quedan solo en tu navegador (`localStorage`); sin cuenta y nada se envía.

## Campos de entrada

| JSON | Campos de entrada | |
|---|---|---|
| `kit` | Kit | texto no vacío |
| `component` | Componente | texto no vacío |
| `stock` | Stock | entero ≥ 0 |
| `per_kit` | Por kit | entero positivo |

## Cómo ejecutar

```sh
python agent.py --lang es input.json
python agent.py --schema
python agent.py --lang es --jsonl < batches.jsonl
node tests/run.mjs
```

## GitHub Actions

Aún no están en este repositorio: `examples/`, pruebas Python (`test_agent.py`) y workflow de CI. Atención: `python agent.py --example` espera `examples/input.json`, así que fallará hasta que se añadan los ejemplos. Se preparó un workflow de CI sugerido por separado para revisión y aún no está publicado.

## Límites honestos

Es una calculadora determinista pequeña, no un sistema de inventario: no se conecta a ningún ERP, transportista o marketplace, no valida contra stock real, y las decisiones valen lo que valgan las filas escritas. Los valores monetarios son centavos enteros donde el campo lo indica.
