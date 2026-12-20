# ARA 3158 · Montagem de kits

![ARA 3158](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Calcular kits completos com componentes disponíveis e identificar os limitantes.

O `agent.py` original da primeira versão deste repositório foi **mantido sem alterações**; este complemento adiciona a interface web, READMEs trilíngues separados, changelog, licença, banner e testes da interface.

## Interface web

Abra o `index.html` no navegador (ou o site do GitHub Pages quando publicado). Edite as linhas, aperte **Calcular** e leia as decisões. Linhas e preferência de idioma ficam só no seu navegador (`localStorage`); sem conta e nada é enviado.

## Campos de entrada

| JSON | Campos de entrada | |
|---|---|---|
| `kit` | Kit | texto não vazio |
| `component` | Componente | texto não vazio |
| `stock` | Estoque | inteiro ≥ 0 |
| `per_kit` | Por kit | inteiro positivo |

## Como rodar

```sh
python agent.py --lang pt input.json
python agent.py --schema
python agent.py --lang pt --jsonl < batches.jsonl
node tests/run.mjs
```

## GitHub Actions

Ainda não estão neste repositório: `examples/`, testes Python (`test_agent.py`) e workflow de CI. Atenção: `python agent.py --example` espera `examples/input.json`, então falha até os exemplos serem adicionados. Um workflow de CI sugerido foi preparado à parte para revisão e ainda não foi publicado.

## Limites honestos

É uma calculadora determinística pequena, não um sistema de estoque: não conecta em ERP, transportadora ou marketplace, não valida contra estoque real, e as decisões valem o que valerem as linhas digitadas. Valores monetários são centavos inteiros onde o campo indica.
