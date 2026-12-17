# Medusa Brute Force Lab

Projeto educacional de laboratório para estudar autenticação, enumeração de serviços e medidas de mitigação utilizando Kali Linux, Medusa, enum4linux e aplicações/serviços vulneráveis em ambiente controlado.

> **Escopo:** todos os testes documentados neste repositório são destinados exclusivamente a ambientes próprios e isolados para fins de estudo. Não execute testes contra sistemas de terceiros sem autorização explícita.

## Objetivos

- Compreender tentativas de autenticação automatizadas com Medusa.
- Reconhecer serviços expostos com Nmap.
- Registrar enumeração SMB e testes controlados em FTP e aplicação web DVWA.
- Analisar resultados e propor medidas defensivas.

## Ambiente observado

| Componente | Informação registrada |
|---|---|
| Máquina de testes | Kali Linux |
| Aplicação web | DVWA |
| Host de laboratório | 192.168.56.102 |
| FTP identificado | vsftpd 2.3.4 |
| SMB identificado | Samba 3.0.20-Debian (enum4linux/srvinfo) |
| Ferramentas | Nmap, Medusa 2.3 e enum4linux 0.9.1 |

## Estrutura

- `images/`: capturas de tela organizadas por etapa.
- `wordlists/`: listas de usuários e senhas de laboratório.
- `commands/`: comandos utilizados e explicação dos parâmetros.
- `reports/`: relatórios dos cenários e resultados.

## Andamento dos testes

| Cenário | Estado | Evidência |
|---|---|---|
| Reconhecimento com Nmap | Registrado | Saída identifica FTP, SSH, HTTP e SMB |
| FTP com Medusa | Resultado positivo registrado | Medusa encontrou uma combinação válida no laboratório |
| Acesso web ao DVWA | Concluído | Captura do navegador mostra a página/formulário de login |
| Teste HTTP do DVWA com Medusa | Tentativa relatada como realizada | Comando informado pelo autor; captura comprova o acesso à tela de login. Não atribuir descoberta de credencial sem evidência específica |
| Enumeração SMB com enum4linux | <strong>Concluída</strong> | Sessão nula, workgroup/servidor, compartilhamentos, usuários/grupos e política parcial de senhas |
| Password spraying/brute force SMB | Não demonstrado | As capturas disponíveis são de enumeração, não de tentativas automatizadas de senha |
| Mitigações | Pendente | Consolidar recomendações após os cenários |

## Relatórios

- [FTP](reports/ftp.md)
- [DVWA](reports/dvwa.md)
- [SMB](reports/smb.md)

## Observações

- As credenciais exibidas nas evidências são apresentadas como credenciais de laboratório, conforme informado pelo autor.
- A evidência do DVWA demonstra a aplicação acessível e sua tela de login; não demonstra, por si só, uma credencial descoberta pelo Medusa.
- A enumeração SMB foi realizada com enum4linux. A sessão nula permitiu obter informações do serviço, compartilhamentos, contas/grupos e política parcial.
- Os resultados são limitados ao que foi capturado e documentado; não representam uma auditoria completa do sistema.

## Mitigações a estudar

- Senhas fortes, únicas e armazenadas com hash adequado.
- Limitação de tentativas e atrasos progressivos.
- Bloqueio temporário e detecção de padrões anormais de autenticação.
- Desativação de contas, sessões anônimas e serviços desnecessários.
- Restrições de acesso por rede e princípio do menor privilégio.
- Revisão de permissões em compartilhamentos SMB.
- Monitoramento e alertas para tentativas repetidas e enumeração.
- Preferência por protocolos seguros e desativação de serviços legados quando possível.

## Aviso

Este repositório é material de estudo. Utilize as ferramentas somente em laboratórios próprios, isolados e autorizados.
