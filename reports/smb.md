# Relatório — SMB

**Estado:** reconhecimento inicial registrado; enumeração de usuários e password spraying pendentes.

## 1. Reconhecimento

A captura do Nmap registra as portas 139/tcp e 445/tcp abertas, identificadas como NetBIOS/SMB, com Samba smbd 3.X–4.X.

Comando de reconhecimento registrado:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.102
```

## 2. O que está comprovado

- O host de laboratório respondeu ao reconhecimento.
- As portas associadas ao SMB (139 e 445) apareceram abertas.
- O Nmap identificou Samba como serviço.

## 3. O que ainda está pendente

As evidências recebidas não demonstram:

- Enumeração de contas/usuários SMB.
- Execução de password spraying.
- Resultado de autenticação SMB.
- Controles de bloqueio ou detecção.

Não registrar esses itens como executados até que existam evidências.

## 4. Mitigações a estudar

- Desabilitar SMBv1 quando não for necessário.
- Restringir SMB por firewall e segmentação de rede.
- Aplicar políticas de senha e proteção contra tentativas repetidas.
- Remover contas e compartilhamentos desnecessários.
- Monitorar eventos de autenticação e acessos a compartilhamentos.
- Aplicar o princípio do menor privilégio.

**Conclusão atual:** SMB identificado no reconhecimento; demais etapas pendentes.
