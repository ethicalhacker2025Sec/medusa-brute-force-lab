# 05 — Enumeração e avaliação de autenticação SMB

## Objetivo

Identificar a exposição do SMB e avaliar controles de autenticação em contas fictícias do laboratório.

## Reconhecimento

Confirme as portas SMB no resultado do Nmap. SMB costuma utilizar TCP 445 e, em ambientes legados, pode também expor TCP 139. Não presuma que estejam abertas: valide no alvo.

## Enumeração

Use ferramentas de enumeração apenas contra o Metasploitable 2 e registre quais informações foram expostas. A disponibilidade de enumeração anônima depende da configuração do serviço.

Documente:
- nome do host e domínio/workgroup, se divulgados;
- compartilhamentos listados;
- permissões observadas;
- possibilidade de sessão anônima;
- informações que deveriam ser restritas.

## Password Spraying — conceito e avaliação segura

Password spraying consiste em testar uma senha candidata contra várias contas, em vez de testar muitas senhas em uma única conta. Isso pode reduzir a chance de acionar controles simples por conta, mas continua sendo uma atividade de tentativa de autenticação e deve ser monitorada.

Para a demonstração, use uma única senha fictícia e um conjunto mínimo de contas de teste criadas por você. Não use listas de usuários reais nem faça tentativas em massa. Se o ambiente não tiver contas de teste suficientes, documente o cenário conceitualmente e avalie os controles sem executar o spray.

## Resultados

| Item | Resultado |
|---|---|
| Portas SMB observadas | PREENCHER |
| Versão/protocolo | PREENCHER |
| Enumeração anônima | PREENCHER |
| Compartilhamentos expostos | PREENCHER |
| Contas de teste utilizadas | PREENCHER |
| Bloqueio/limitação observado | PREENCHER |

## Recomendações

Desabilitar SMBv1, restringir SMB por firewall e segmentação, remover compartilhamentos desnecessários, aplicar menor privilégio, usar senhas exclusivas e monitorar falhas de autenticação. Em ambientes Windows, avaliar políticas de bloqueio inteligentes e autenticação multifator onde aplicável.
