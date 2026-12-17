# Relatório — SMB / Enumeração com enum4linux

**Estado:** enumeração SMB executada e evidenciada; password spraying não demonstrado.

## 1. Alvo e ferramenta

- Alvo: `192.168.56.102`
- Ferramenta: enum4linux v0.9.1
- Comando visível na captura:

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```

A execução foi concluída, conforme a saída exibida, em 17 de dezembro de 2026.

## 2. Resultados observados

### 2.1 Workgroup e sessão nula

- Workgroup identificado: `WORKGROUP`.
- O servidor aceitou sessão com usuário vazio e senha vazia (null session).
- A enumeração também identificou o domínio/grupo de trabalho `METASPLOITABLE` em consultas SMB.

### 2.2 Informações do serviço e sistema

A saída obtida por `srvinfo` identificou:

- Servidor: `metasploitable`.
- Samba: `3.0.20-Debian`.
- Plataforma: Linux, identificador 500.
- Versão do sistema reportada: 4.9.

A consulta por `smbclient` não conseguiu obter as informações do sistema; a identificação acima veio da consulta `srvinfo`.

### 2.3 Compartilhamentos

A enumeração listou os seguintes compartilhamentos:

| Compartilhamento | Resultado observado |
|---|---|
| `print$` | Acesso/listagem negados |
| `tmp` | Mapeamento OK; listagem OK |
| `opt` | Acesso/listagem negados |
| `IPC$` | Serviço IPC identificado; listagem não disponível |
| `ADMIN$` | Acesso/listagem negados |

A captura registra também `NT_STATUS_NETWORK_ACCESS_DENIED` durante tentativa de listagem de compartilhamentos.

### 2.4 Usuários e grupos

A saída apresenta enumeração de contas por SID/RID cycling, incluindo contas como:

- `Administrator`
- `root`
- `msfadmin`
- `user`
- `postgres`
- `www-data`
- `ftp`
- `mysql`
- `daemon`
- `nobody`

Também foram listados grupos como `Domain Admins`, `Domain Users` e `Domain Guests`, além de contas e grupos locais. A enumeração exibida contém diversas outras entradas de serviço; a lista acima é ilustrativa, não exaustiva.

### 2.5 Política de senhas

As capturas mostram duas leituras parciais da política:

- Uma consulta via `rpcclient` reportou complexidade desabilitada e comprimento mínimo 0.
- Outra seção reportou comprimento mínimo 5, flags de complexidade `000000`, idade máxima não definida e contador de bloqueio de conta de 30 minutos.

Como os valores de comprimento mínimo aparecem diferentes nas saídas, devem ser registrados como resultados divergentes de consultas distintas, não consolidados em um único valor definitivo.

### 2.6 Outras informações

- A enumeração NetBIOS identificou serviços Workstation, Messenger e File Server ativos.
- Não foram encontrados compartilhamentos de impressora disponíveis na consulta específica de impressoras.
- A consulta inicial de SID do domínio retornou `NULL SID` e não conseguiu determinar se o host fazia parte de domínio ou workgroup; outras consultas identificaram `WORKGROUP` e `METASPLOITABLE`.

## 3. Interpretação

As evidências comprovam uma enumeração SMB bem-sucedida em várias frentes: sessão nula, identificação de workgroup/servidor, listagem de compartilhamentos, enumeração de usuários/grupos e obtenção parcial de política de senhas.

O compartilhamento `tmp` foi mapeado e listado com sucesso na captura. Isso não comprova, por si só, permissão de escrita ou exploração de arquivos.

## 4. O que não está demonstrado

As capturas não mostram execução de password spraying ou brute force SMB, nem uma autenticação obtida por tentativa automatizada de senhas. Esses resultados não devem ser atribuídos à enumeração com enum4linux.

## 5. Mitigações

- Desabilitar acesso anônimo/null session quando não for necessário.
- Restringir SMB às redes e máquinas que realmente precisam do serviço.
- Revisar permissões dos compartilhamentos, especialmente `tmp`.
- Reduzir a exposição de enumeração de usuários e grupos.
- Aplicar política de senhas consistente e controles contra tentativas repetidas.
- Desabilitar SMBv1 quando aplicável e atualizar versões legadas do Samba.
- Monitorar autenticações anônimas, enumeração e acessos a compartilhamentos.

**Conclusão:** a etapa de enumeração SMB com enum4linux está concluída e evidenciada. Password spraying/brute force SMB permanece não demonstrado.
