# 04 — Auditoria de autenticação no DVWA

## Objetivo

Estudar como um formulário web trata falhas de autenticação e quais controles reduzem tentativas automatizadas.

## Preparação

- Acesse a instância DVWA do laboratório.
- Configure o nível de segurança conforme o roteiro da aula e registre esse nível.
- Use uma conta fictícia exclusiva para o exercício.
- Mantenha a aplicação acessível somente pela rede isolada.

## Teste controlado

Faça poucas tentativas manuais com credenciais de teste para observar:

- mensagem de erro;
- diferenças entre usuário inexistente e senha incorreta;
- presença de CAPTCHA ou atraso progressivo;
- limitação de tentativas;
- registro de eventos;
- comportamento de sessão e cookies.

Se a atividade exigir automação, use apenas o mecanismo de laboratório e a quantidade mínima necessária, respeitando o escopo. Não publique cookies, tokens CSRF, sessões ou credenciais.

## Medusa e formulários web

A autenticação web depende da implementação do formulário, do método HTTP, dos parâmetros, dos tokens e das respostas do servidor. Não existe uma linha de comando universal que funcione para todo formulário. Registre a requisição de teste e confirme na documentação da versão instalada quais opções do módulo web são suportadas. Não copie tokens ou cookies reais para o repositório.

## Resultados

| Controle | Observação |
|---|---|
| Nível DVWA | PREENCHER |
| Mensagem de erro | PREENCHER |
| Limitação de tentativas | PREENCHER |
| CAPTCHA/atraso | PREENCHER |
| Registro de falhas | PREENCHER |
| Evidência | `images/dvwa-...png` |

## Análise

Mensagens de erro distintas podem facilitar enumeração de usuários. Ausência de limitação de tentativas aumenta o risco de adivinhação de senhas. Avalie também proteção CSRF, gestão de sessão e armazenamento seguro de senhas.
