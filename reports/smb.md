# Relatório — SMB / Enumeração e validação de acesso

**Estado:** enumeração SMB concluída; teste de autenticação com Medusa encontrou credencial válida; listagem autenticada de compartilhamentos confirmada com smbclient.

## 1. Alvo e ferramentas

- Alvo: 192.168.56.102
- Enumeração: enum4linux v0.9.1
- Teste de autenticação: Medusa v2.3, módulo smbnt
- Validação da listagem: smbclient

## 2. Enumeração com enum4linux

Comando registrado:

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```

A execução foi concluída em 17 de dezembro de 2026.

- Workgroup identificado: WORKGROUP.
- O servidor aceitou sessão com usuário e senha vazios (null session).
- Consultas SMB também identificaram METASPLOITABLE.
- A consulta srvinfo identificou servidor metasploitable e Samba 3.0.20-Debian.
- A enumeração por SID/RID identificou diversas contas e grupos.
- Foram listados compartilhamentos como print$, tmp, opt, IPC$ e ADMIN$.
- O compartilhamento tmp teve mapeamento e listagem OK na consulta registrada.
- As consultas de política de senhas apresentaram valores divergentes para o comprimento mínimo (0 e 5); ambos permanecem registrados como resultados distintos.

## 3. Teste SMB com Medusa

Comando registrado:

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P passwords_spray.txt -M smbnt -t 2 -T 50
```

A captura mostra quatro nomes de usuário e sete senhas nas listas utilizadas.

O Medusa retornou ACCOUNT FOUND para a conta de laboratório msfadmin e informou SUCCESS com ADMIN$ - Access Allowed. A credencial encontrada está registrada na evidência original do terminal; por segurança, o valor da senha não é reproduzido neste relatório.

## 4. Validação adicional com smbclient

A captura adicional mostra:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

Após a solicitação de senha, o servidor retornou a listagem:

| Compartilhamento | Tipo | Comentário |
|---|---|---|
| print$ | Disk | Printer Drivers |
| tmp | Disk | oh noes! |
| opt | Disk | — |
| IPC$ | IPC | Serviço IPC do servidor Samba |
| ADMIN$ | IPC | Serviço IPC do servidor Samba |
| msfadmin | Disk | Home Directories |

A listagem também identificou WORKGROUP e o servidor master METASPLOITABLE.

Essa captura confirma que a listagem autenticada de compartilhamentos foi obtida usando a conta msfadmin. A imagem não exibe a senha digitada; a associação com a credencial encontrada decorre da saída anterior do Medusa.

A captura comprova a listagem dos compartilhamentos, mas não comprova leitura de arquivos, escrita ou execução dentro deles.

## 5. Interpretação

As evidências demonstram:
- Exposição de informações SMB por sessão nula.
- Enumeração de compartilhamentos, usuários e grupos.
- Indicadores de política de senha fraca nas consultas apresentadas, com divergência entre leituras.
- Credencial de laboratório aceita pelo serviço SMB.
- Acesso permitido ao recurso ADMIN$ reportado pelo Medusa.
- Listagem autenticada de compartilhamentos com smbclient.

## 6. Mitigações

- Desabilitar sessões nulas e enumeração anônima quando não forem necessárias.
- Substituir credenciais padrão/fracas e impedir reutilização de senhas.
- Restringir SMB às redes e máquinas que realmente precisam do serviço.
- Revisar permissões de ADMIN$ e dos demais compartilhamentos.
- Aplicar política de senha consistente e controles contra tentativas repetidas.
- Desabilitar SMBv1 quando aplicável e atualizar versões legadas do Samba.
- Monitorar falhas e sucessos de autenticação, enumeração e acesso a compartilhamentos.

**Conclusão:** enumeração SMB com enum4linux, teste de autenticação com Medusa e listagem autenticada com smbclient estão concluídos e evidenciados.
