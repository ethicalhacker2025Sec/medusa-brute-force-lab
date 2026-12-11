# Relatório Parcial — Auditoria de Autenticação

## 1. Objetivo

Este projeto tem como objetivo estudar mecanismos de autenticação, identificar configurações inseguras e compreender riscos relacionados a ataques de força bruta e password spraying em um ambiente de laboratório controlado.

O laboratório utiliza Kali Linux como máquina de análise e Metasploitable 2 como máquina de destino.

## 2. Ambiente utilizado

| Componente | Informação |
|---|---|
| Máquina de análise | Kali Linux |
| Máquina de destino | Metasploitable 2 |
| IP do Kali | 192.168.83.130 |
| IP do Metasploitable 2 | 192.168.83.131 |
| Ferramenta de reconhecimento | Nmap 7.991 |
| Ferramenta de auditoria | Medusa 2.3 |
| Serviço FTP | vsftpd 2.3.4 |
| Serviço SMB | Samba |

## 3. Validação da conectividade

Foi executado:

```bash
ping -c 4 192.168.83.131
```

Resultado: quatro pacotes enviados, quatro recebidos e nenhuma perda.

A comunicação entre as máquinas foi confirmada por ICMP. O isolamento da rede deve ser confirmado nas configurações do VirtualBox.

## 4. Reconhecimento de serviços

Comando executado:

```bash
nmap -sV 192.168.83.131
```

Foram identificadas 23 portas TCP abertas entre as mil portas examinadas.

Entre os serviços encontrados estão FTP, SSH, Telnet, HTTP, SMB, MySQL, PostgreSQL, VNC e outros.

Os serviços FTP, SMB e HTTP foram selecionados como relevantes para o planejamento das etapas de auditoria.

## 5. Verificação de autenticação anônima FTP

Comando executado:

```bash
nmap -p21 -sV --script ftp-anon 192.168.83.131
```

Resultado:

```text
21/tcp open ftp vsftpd 2.3.4
ftp-anon: Anonymous FTP login allowed (FTP code 230)
```

A resposta confirma que o servidor FTP permite autenticação anônima.

### Risco identificado

O acesso anônimo pode permitir que usuários sem credenciais individuais acessem arquivos disponibilizados pelo servidor.

### Recomendações

- Desabilitar o acesso anônimo quando não for necessário.
- Restringir permissões de leitura e escrita.
- Monitorar registros de acesso.
- Preferir SFTP ou FTPS para transferência de arquivos.
- Restringir o acesso por firewall.

## 6. Preparação da ferramenta Medusa

Foi identificada a versão Medusa 2.3.

O módulo FTP foi consultado com:

```bash
medusa -M ftp -q
```

O resultado confirmou a disponibilidade do módulo `ftp.mod` versão 2.1.

Foram identificados os modos NORMAL, EXPLICIT e IMPLICIT.

## 7. Preparação das wordlists

Foram criados dois arquivos com dados fictícios:

**users.txt**
- labuser
- ftpuser
- adminlab

**passwords.txt**
- Lab@2026
- Teste@123
- SenhaIncorreta

A quantidade de entradas foi validada com:

```bash
wc -l users.txt passwords.txt
```

Resultado:

```text
3 users.txt
3 passwords.txt
6 total
```

As listas permitem nove combinações possíveis. Nenhuma tentativa de autenticação com essas listas foi contabilizada nesta etapa.

## 8. Planejamento dos demais cenários

### DVWA — Autenticação Web

Foi planejada a utilização do Damn Vulnerable Web Application para estudar mecanismos de autenticação e riscos em formulários web.

A disponibilidade da aplicação ainda precisa ser confirmada.

### SMB — Autenticação e enumeração

O reconhecimento identificou as portas 139 e 445 abertas, associadas ao serviço Samba.

A enumeração detalhada e a avaliação de autenticação ainda estão pendentes.

## 9. Resultados confirmados

- Conectividade ICMP entre as máquinas.
- Reconhecimento de serviços com Nmap.
- Identificação de 23 portas TCP abertas.
- Acesso anônimo permitido no FTP.
- Medusa instalada e módulo FTP disponível.
- Wordlists fictícias criadas e verificadas.

## 10. Atividades pendentes

- Confirmar o isolamento da rede virtual.
- Verificar manualmente o acesso anônimo FTP e suas permissões.
- Executar a auditoria controlada de autenticação FTP.
- Confirmar e preparar o ambiente DVWA.
- Realizar a enumeração e auditoria SMB.
- Documentar os resultados e evidências dos testes.
- Implementar e avaliar recomendações de mitigação.

## 11. Conclusão parcial

O reconhecimento inicial demonstrou uma superfície de ataque ampla no ambiente Metasploitable 2.

A principal configuração insegura confirmada até o momento foi a permissão de autenticação anônima no serviço FTP.

O laboratório também foi preparado para estudos posteriores de autenticação com a ferramenta Medusa.

As demais avaliações permanecem planejadas e não são apresentadas como testes concluídos.

O projeto segue em desenvolvimento, com foco em aprendizado prático, documentação técnica e boas práticas de segurança da informação.
