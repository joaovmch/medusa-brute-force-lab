# Relatório — DVWA

**Estado:** aplicação acessível; teste de força bruta pendente.

## 1. Evidências recebidas

As capturas mostram:

- Página inicial do Damn Vulnerable Web Application (DVWA).
- Formulário de login com campos de usuário e senha.
- Acesso pelo navegador ao endereço `http://192.168.56.102/dvwa/login.php`.

## 2. O que está comprovado

As imagens comprovam que a interface do DVWA foi carregada e que a página de autenticação estava acessível a partir da máquina utilizada no laboratório.

## 3. O que ainda não está comprovado

Até o momento, não foi apresentada saída de execução do Medusa ou de outra ferramenta contra o formulário DVWA. Portanto, não é possível afirmar que o cenário de força bruta web foi executado ou concluído.

Também não há evidência suficiente para registrar o nível de segurança configurado no DVWA, o comportamento do formulário diante de tentativas inválidas ou uma autenticação encontrada.

## 4. Próximos registros necessários

Quando o teste autorizado no laboratório for realizado, documentar:

- Nível de segurança configurado no DVWA.
- Parâmetros e comportamento do formulário.
- Ferramenta e método de teste utilizados.
- Resultado observado, incluindo falhas e eventuais controles.
- Capturas de tela e saída relevante.
- Mitigações aplicáveis.

## 5. Mitigações a avaliar

- Limitação de tentativas por conta e origem.
- Atrasos progressivos e bloqueio temporário.
- Mensagens de erro que não revelem se o usuário existe.
- Proteção contra automação abusiva.
- Registro, monitoramento e alertas de autenticação.
- MFA quando aplicável.

**Conclusão atual:** DVWA acessível no laboratório. Teste de força bruta web permanece pendente.
