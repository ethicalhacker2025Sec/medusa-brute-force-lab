# 06 — Mitigações, análise e conclusão

## Principais riscos observados

Preencha esta seção com base nos resultados reais do laboratório. Exemplos de categorias de risco:

- serviço legado exposto sem necessidade;
- credenciais fracas ou reutilizadas;
- ausência de limitação de tentativas;
- enumeração excessiva de usuários/compartilhamentos;
- protocolos sem proteção adequada em trânsito;
- monitoramento insuficiente.

## Matriz de mitigação

| Risco | Mitigação | Evidência de validação |
|---|---|---|
| FTP sem criptografia | Preferir SFTP/FTPS; restringir rede | Configuração e captura |
| Tentativas repetidas | Rate limiting, atraso progressivo e bloqueio inteligente | Teste de controle |
| Senhas fracas/reutilizadas | Política de senhas e MFA | Política configurada |
| SMB legado | Desabilitar SMBv1 e restringir portas | Inventário/configuração |
| Enumeração excessiva | Restringir permissões e acesso anônimo | Teste com conta sem privilégio |
| Falta de visibilidade | Centralizar logs e alertas | Evento registrado |

## Conclusão

Descreva o que foi aprendido, quais controles funcionaram, quais lacunas permaneceram e quais melhorias seriam prioritárias. Diferencie sempre vulnerabilidade confirmada, hipótese e limitação do teste.

## Limitações

O laboratório é controlado e não representa necessariamente o comportamento de uma rede corporativa. Resultados dependem das versões, configurações, contas e serviços presentes no momento do teste.
