# 01 — Preparação do laboratório

## Objetivo

Montar um ambiente reproduzível e isolado para estudar autenticação e controles contra tentativas indevidas de acesso.

## Topologia

- Kali Linux: estação de auditoria.
- Metasploitable 2: alvo com serviços deliberadamente vulneráveis.
- DVWA: aplicação web de treinamento; pode residir em uma terceira VM ou contêiner.

## Rede

No VirtualBox, configure as interfaces das VMs em uma rede **Host-Only** ou **Rede Interna**. Para este exercício, não exponha os serviços vulneráveis à internet nem a uma rede corporativa.

Confirme que as VMs conseguem se comunicar entre si. Registre os endereços IP atribuídos. Se precisar baixar atualizações, faça isso separadamente e retorne o laboratório à rede isolada antes dos testes.

## Identificação de IP

No Kali:

```bash
ip -br addr
ip route
```

No Metasploitable 2:

```bash
ifconfig
```

Registre os valores:

| Ativo | IP | Observações |
|---|---|---|
| Kali | `PREENCHER` | Interface Host-Only |
| Metasploitable 2 | `PREENCHER` | Interface Host-Only |
| DVWA | `PREENCHER` | Se hospedado separadamente |

## Verificação inicial

A partir do Kali, teste conectividade somente com o IP conhecido da VM:

```bash
ping -c 4 IP_DO_ALVO
```

Se não houver resposta, verifique modo de rede, máscara, firewall e interface. A ausência de resposta ICMP não prova que o host esteja desligado.

## Evidência

Salve em `images/` uma captura mostrando a configuração Host-Only e outra com os IPs das VMs. Oculte dados que não pertençam ao laboratório.
