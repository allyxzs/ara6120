# 🧺 ARA 6120 · Planejador · Piquenique e Parque

[![CI](https://github.com/allyxzs/ara6120/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6120/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara6120/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara6120/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara6120/)

## Sobre
Agent local-first e trilíngue de lazer para **Piquenique e Parque** no papel de **Planejador**. **Função:** Piqueniques com cardápio e local. Planeje datas, tarefas, orçamento e lembretes do seu tempo livre.

- 🧺 Piqueniques com cardápio e local
- 🧺 Piquenique e Parque: defina a data alvo e trabalhe de trás para frente
- 🧺 Confira antes o tempo, horários e regras locais
- 🧺 Deixe espaço no plano para descanso e surpresas

## Print
![ARA 6120 screenshot](docs/screenshot.png)

## Demonstração
![ARA 6120 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador — dados de viagem, localização, fotos e família nunca saem deste aparelho.

## Privacidade e limites
Privado por desenho: dados de viagem, localização, fotos e família nunca saem deste aparelho. Sem contas e sem rastreamento — tudo fica salvo só no seu navegador (localStorage). Ferramenta educativa de lazer: confira sempre previsões oficiais de tempo e maré, regras do parque e orientações de segurança antes de ir, e respeite as regras locais e a natureza.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara6120.cr` with specs in `spec/ara6120_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
