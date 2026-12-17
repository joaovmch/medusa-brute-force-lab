# Relatório — SMB / Enumeração e teste de autenticação com Medusa

**Estado:** enumeração SMB concluída; teste de autenticação com Medusa concluído com credencial válida identificada.

## 1. Alvo e ferramentas

- Alvo: `192.168.56.102`
- Enumeração: enum4linux v0.9.1
- Teste de autenticação: Medusa v2.3, módulo `smbnt`

## 2. Enumeração com enum4linux

Comando registrado na captura:

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```

A execução foi concluída em 17 de dezembro de 2026.

### 2.1 Workgroup, sessão e servidor

- Workgroup identificado: `WORKGROUP`.
- O servidor aceitou sessão com usuário vazio e senha vazia (null session).
- Consultas SMB também identificaram `METASPLOITABLE`.
- A consulta `srvinfo` identificou servidor `metasploitable`, Samba `3.0.20-Debian`, plataforma Linux (identificador 500) e versão reportada 4.9.
- A consulta por `smbclient` não conseguiu obter as informações do sistema; a identificação acima veio de `srvinfo`.

### 2.2 Compartilhamentos

| Compartilhamento | Resultado observado |
|---|---|
| `print$` | Acesso/listagem negados |
| `tmp` | Mapeamento OK; listagem OK |
| `opt` | Acesso/listagem negados |
| `IPC$` | Serviço IPC identificado; listagem não disponível |
| `ADMIN$` | Acesso/listagem negados na enumeração anônima |

A captura registra também `NT_STATUS_NETWORK_ACCESS_DENIED` durante tentativa de listagem.

### 2.3 Usuários e grupos

A enumeração por SID/RID identificou diversas contas, incluindo `Administrator`, `root`, `msfadmin`, `user`, `postgres`, `www-data`, `ftp`, `mysql`, `daemon` e `nobody`. Também foram listados grupos como `Domain Admins`, `Domain Users` e `Domain Guests`.

### 2.4 Política de senhas

As capturas mostram leituras parciais divergentes:
- Uma consulta via `rpcclient` reportou complexidade desabilitada e comprimento mínimo 0.
- Outra seção reportou comprimento mínimo 5, flags de complexidade `000000`, idade máxima não definida e contador de bloqueio de conta de 30 minutos.

Os valores de comprimento mínimo devem permanecer registrados como resultados divergentes de consultas distintas.

## 3. Teste SMB com Medusa

A captura mostra a criação de duas listas e a execução do comando:

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P passwords_spray.txt -M smbnt -t 2 -T 50
```

### 3.1 Listas utilizadas

Usuários registrados em `smb_users.txt`:
- `user`
- `msfadmin`
- `service`
- `admin`

Senhas registradas em `passwords_spray.txt`:
- `123456`
- `password`
- `12345`
- `admin`
- `senha123`
- `Welcome123`
- `msfadmin`

A saída mostra as verificações para as combinações dessas listas.

### 3.2 Resultado comprovado

O Medusa retornou explicitamente:

```text
ACCOUNT FOUND: [smbnt] Host: 192.168.56.102
User: msfadmin
Password: msfadmin
[SUCCESS (ADMIN$ - Access Allowed)]
```

**Resultado:** autenticação SMB bem-sucedida com a conta `msfadmin` e confirmação de acesso permitido ao compartilhamento administrativo `ADMIN$`, conforme a saída do Medusa.

Esse resultado é distinto da enumeração anônima anterior: a primeira etapa coletou informações sem credenciais; a segunda testou combinações de usuário/senha e identificou uma combinação aceita.

## 4. Interpretação e impacto

As evidências demonstram:
- Exposição de informações SMB por sessão nula.
- Enumeração de compartilhamentos, usuários e grupos.
- Política de senha com indicadores fracos nas consultas apresentadas.
- Uma combinação de credenciais de laboratório aceita pelo serviço SMB.
- Acesso permitido ao recurso `ADMIN$` para a combinação encontrada.

A evidência não demonstra escrita, alteração ou execução de arquivos no compartilhamento; registra somente autenticação aceita e acesso permitido informado pelo módulo.

## 5. Mitigações

- Desabilitar sessões nulas e enumeração anônima quando não forem necessárias.
- Substituir credenciais padrão/fracas e impedir reutilização de senhas.
- Restringir SMB às redes e máquinas que realmente precisam do serviço.
- Revisar permissões de `ADMIN$` e dos demais compartilhamentos.
- Aplicar política de senha consistente e controles contra tentativas repetidas.
- Desabilitar SMBv1 quando aplicável e atualizar versões legadas do Samba.
- Monitorar falhas e sucessos de autenticação, enumeração e acesso a compartilhamentos.

**Conclusão:** enumeração SMB com enum4linux e teste de autenticação SMB com Medusa estão concluídos e evidenciados. O Medusa identificou `msfadmin:msfadmin` e reportou `ADMIN$ - Access Allowed`.
