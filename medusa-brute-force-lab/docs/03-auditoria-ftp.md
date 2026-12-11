# 03 — Auditoria de autenticação FTP

## Objetivo

Avaliar, em um servidor FTP do laboratório, a exposição do serviço e a resistência dos controles de autenticação.

## Pré-condições

- Confirmar no Nmap que FTP está ativo no IP do Metasploitable 2.
- Confirmar autorização e escopo.
- Usar somente contas e senhas fictícias criadas para o laboratório.
- Limitar o teste a poucas tentativas e observar o comportamento do serviço.

## Wordlists

Os arquivos `wordlists/users.txt` e `wordlists/passwords.txt` contêm valores fictícios. Não os utilize fora do laboratório.

## Medusa

Consulte primeiro a ajuda e a versão instalada:

```bash
medusa -h
medusa -d
```

A sintaxe e os parâmetros podem variar conforme a versão e os módulos compilados. Para este projeto, documente a configuração do teste e use a ajuda local do módulo FTP para confirmar os parâmetros suportados.

**Execução:** faça uma demonstração de escopo reduzido, com uma conta de teste autorizada e uma lista mínima. Evite automação de tentativas em massa. Registre o número de tentativas, intervalo, resposta do serviço e se houve bloqueio ou limitação.

## Validação

Um resultado positivo da ferramenta deve ser confirmado por um login manual controlado, sem expor a senha em capturas ou no GitHub. Não confunda uma resposta ambígua do serviço com autenticação bem-sucedida.

## Resultados

| Item | Resultado |
|---|---|
| IP/porta | PREENCHER |
| Versão do FTP | PREENCHER |
| Tentativas realizadas | PREENCHER |
| Controle de bloqueio/limite | PREENCHER |
| Acesso validado? | PREENCHER |
| Evidência | `images/ftp-...png` |

## Discussão

FTP tradicional não protege adequadamente as credenciais em trânsito. Recomenda-se desativar FTP simples quando possível e adotar SFTP ou FTPS, restringir acesso por rede, aplicar autenticação forte e monitorar falhas.
