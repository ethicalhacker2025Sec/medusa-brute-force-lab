# Referência de comandos

> Execute apenas no laboratório autorizado. Substitua `IP_DO_ALVO` pelo endereço da VM vulnerável.

## Informações de rede

```bash
ip -br addr
ip route
ping -c 4 IP_DO_ALVO
```

## Reconhecimento

```bash
nmap -sV -oN nmap-servicos.txt IP_DO_ALVO
nmap -sV -sC -p- -oN nmap-detalhado.txt IP_DO_ALVO
```

## Medusa

```bash
medusa -h
medusa -d
```

Consulte a ajuda específica do módulo FTP ou HTTP disponível na versão instalada antes de montar qualquer teste. Os parâmetros de autenticação web variam conforme o formulário e a versão. Mantenha os testes em pequena escala, com contas fictícias.

## Higiene de evidências

Antes de publicar:
- remova senhas, hashes, tokens, cookies e chaves;
- não inclua arquivos de configuração com segredos;
- revise IPs e nomes que possam identificar redes externas;
- não publique resultados não executados como se fossem reais.
