# Laboratório de Auditoria de Autenticação com Kali Linux e Medusa

> Projeto educacional de segurança ofensiva em laboratório isolado. Os testes devem ser executados exclusivamente em sistemas próprios ou com autorização explícita.

## Objetivo

Demonstrar, documentar e analisar riscos associados a senhas fracas e mecanismos de autenticação expostos, utilizando Kali Linux, Medusa, Nmap e serviços de laboratório (Metasploitable 2 e DVWA).

## Escopo e segurança

- Ambiente: máquinas virtuais controladas pelo estudante.
- Rede recomendada: **Host-Only** ou rede interna isolada.
- Alvos: somente IPs das VMs de laboratório.
- Não utilizar wordlists externas extensas nem testar serviços de terceiros.
- Interromper os testes caso haja instabilidade, bloqueio inesperado ou impacto no ambiente.
- O projeto não contém credenciais reais.

## Arquitetura

| Máquina | Papel | Observações |
|---|---|---|
| Kali Linux | Estação de auditoria | Nmap, Medusa e ferramentas auxiliares |
| Metasploitable 2 | Alvo de laboratório | FTP e SMB, conforme serviços ativos |
| DVWA | Aplicação web vulnerável | Pode estar em VM ou contêiner separado |

O DVWA não é necessariamente instalado por padrão no Metasploitable 2. Registre onde ele está hospedado e seu endereço IP.

## Estrutura

```text
medusa-brute-force-lab/
├── README.md
├── docs/
├── wordlists/
├── commands/
├── scripts/
└── images/
```

## Roteiro de execução

1. [Preparação e isolamento](docs/01-preparacao-laboratorio.md)
2. [Reconhecimento e enumeração](docs/02-reconhecimento.md)
3. [Auditoria de autenticação FTP](docs/03-auditoria-ftp.md)
4. [Testes controlados no DVWA](docs/04-auditoria-dvwa.md)
5. [Enumeração e Password Spraying SMB](docs/05-auditoria-smb.md)
6. [Mitigações e conclusão](docs/06-mitigacoes.md)

## Wordlists

Os arquivos em `wordlists/` são pequenos e fictícios, destinados somente ao laboratório. Não reutilize essas senhas em contas reais.

## Evidências

Salve capturas de tela em `images/`, removendo credenciais, tokens, cookies e informações pessoais. Identifique cada imagem com etapa, data e objetivo. Não inclua prints fabricados como evidência de execução.

## Registro dos resultados

Para cada teste, registre:

- data e horário;
- IP do alvo e serviço/porta;
- ferramenta e versão;
- comando executado (sem segredos);
- quantidade de tentativas;
- resultado observado;
- evidência correspondente;
- impacto e recomendação.

## Critérios de conclusão

- [ ] Rede isolada validada.
- [ ] IPs das VMs registrados.
- [ ] Serviços identificados com Nmap.
- [ ] Teste FTP documentado.
- [ ] Teste web documentado.
- [ ] SMB avaliado de forma controlada.
- [ ] Mitigações relacionadas aos achados.
- [ ] Evidências reais adicionadas.
- [ ] Nenhuma credencial real publicada.

## Aviso

Este material é para aprendizado e auditoria autorizada. A responsabilidade por obter autorização e manter o laboratório isolado é do operador.
