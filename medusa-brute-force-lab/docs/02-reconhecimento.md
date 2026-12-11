# 02 — Reconhecimento e enumeração

## Objetivo

Identificar os serviços disponibilizados pelo alvo antes de qualquer teste de autenticação.

## Verificação de conectividade

```bash
ping -c 4 IP_DO_ALVO
```

## Descoberta de serviços

Execute somente contra a VM de laboratório:

```bash
nmap -sV -oN ../images/nmap-servicos.txt IP_DO_ALVO
```

Para uma inspeção mais detalhada das portas TCP:

```bash
nmap -sV -sC -p- -oN ../images/nmap-detalhado.txt IP_DO_ALVO
```

A varredura completa pode demorar. Em laboratório compartilhado, prefira começar pelas portas necessárias e evite opções agressivas.

## Interpretação

- `open`: há um serviço aceitando conexões na porta.
- `closed`: o host respondeu, mas não há serviço escutando naquela porta.
- `filtered`: o Nmap não conseguiu determinar o estado, frequentemente por filtragem.

Registre serviço, porta, versão identificada e justificativa para incluí-lo no escopo. A identificação de versão é uma pista, não uma confirmação de vulnerabilidade.

## Tabela de resultados

| Porta | Serviço | Versão observada | Incluído no escopo? |
|---|---|---|---|
| PREENCHER | PREENCHER | PREENCHER | Sim/Não |

## Evidência

Inclua a saída real do Nmap e uma captura de tela em `images/`. Remova endereços externos e dados que não sejam necessários.
