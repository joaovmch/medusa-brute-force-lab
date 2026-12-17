# Medusa Brute Force Lab

Projeto educacional de laboratório para estudar autenticação, ataques de força bruta e medidas de mitigação utilizando Kali Linux, Medusa e aplicações/serviços vulneráveis em ambiente controlado.

> **Escopo:** todos os testes documentados neste repositório são destinados exclusivamente a ambientes próprios e isolados para fins de estudo. Não execute testes contra sistemas de terceiros sem autorização explícita.

## Objetivos

- Compreender tentativas de autenticação automatizadas com Medusa.
- Reconhecer serviços expostos com Nmap.
- Registrar testes controlados em FTP e aplicação web DVWA.
- Analisar os resultados e propor medidas defensivas.

## Ambiente observado

| Componente | Informação registrada |
|---|---|
| Máquina de testes | Kali Linux |
| Aplicação web | DVWA |
| Host de laboratório | 192.168.56.102 |
| FTP identificado | vsftpd 2.3.4 |
| SMB identificado | Samba smbd 3.X–4.X |
| Ferramentas | Nmap e Medusa 2.3 |

A topologia e o isolamento de rede ainda precisam ser documentados com evidências específicas.

## Estrutura

- `images/`: capturas de tela organizadas por etapa.
- `wordlists/`: listas de usuários e senhas de laboratório.
- `commands/`: comandos utilizados e explicação dos parâmetros.
- `reports/`: relatórios dos cenários e resultados.

## Andamento dos testes

| Cenário | Estado | Evidência |
|---|---|---|
| Reconhecimento de serviços com Nmap | Registrado | Saída identifica FTP, SSH, HTTP e SMB |
| FTP com Medusa | Resultado positivo registrado | Medusa encontrou uma combinação válida no laboratório |
| Acesso web ao DVWA | Concluído | Captura do navegador mostra a página/formulário de login |
| Teste HTTP do DVWA com Medusa | Tentativa relatada como realizada | Comando informado pelo autor; captura comprova o acesso à tela de login. Não registrar descoberta de credencial sem evidência específica |
| Enumeração e password spraying SMB | Pendente | Portas SMB identificadas; teste ainda não documentado |
| Mitigações | Pendente | A desenvolver após os testes |

## Relatórios

- [FTP](reports/ftp.md)
- [DVWA](reports/dvwa.md)
- [SMB](reports/smb.md)

## Observações

- As credenciais exibidas nas evidências são apresentadas como credenciais de laboratório, conforme informado pelo autor.
- Os resultados são limitados ao que foi capturado e documentado; não representam uma auditoria completa do sistema.
- A evidência atual do DVWA demonstra a aplicação acessível e sua tela de login. Ela não demonstra, por si só, uma credencial descoberta pelo Medusa.
- Os testes pendentes não devem ser interpretados como concluídos.

## Mitigações a estudar

- Senhas fortes, únicas e armazenadas com hash adequado.
- Limitação de tentativas e atrasos progressivos.
- Bloqueio temporário e detecção de padrões anormais de autenticação.
- Desativação de contas e serviços desnecessários.
- Restrições de acesso por rede e princípio do menor privilégio.
- Monitoramento e alertas para tentativas repetidas.
- Preferência por protocolos seguros e desativação de serviços legados quando possível.

## Aviso

Este repositório é material de estudo. Utilize as ferramentas somente em laboratórios próprios, isolados e autorizados.
