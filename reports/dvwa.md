# Relatório — DVWA

**Estado:** acesso à aplicação e tela de login documentados; tentativa de teste HTTP com Medusa relatada pelo autor.

## 1. Evidência de acesso à aplicação

A captura de tela apresentada pelo autor mostra o DVWA aberto no navegador, com o formulário de autenticação visível, no endereço:

`http://192.168.56.102/dvwa/login.php`

Essa captura comprova que a aplicação web estava acessível e que a tela de login foi carregada no navegador.

## 2. Teste HTTP com Medusa

O autor informou a realização de uma tentativa de teste do formulário HTTP do DVWA com o seguinte comando:

```bash
medusa -h 192.168.56.102 -U users.txt -P passwords.txt -M http \
  -m PAGE: '/dvwa/login.php' \
  -m FORM: '/username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 6
```

O comando foi registrado conforme informado, sem alteração de seus parâmetros.

## 3. Resultado e limite da evidência

O resultado apresentado para esta etapa é a abertura do DVWA no navegador e a captura da tela de login. Isso comprova a acessibilidade da interface web.

A captura da página de login não deve ser confundida com uma confirmação de credenciais encontradas pelo Medusa. Não há, no material atualmente documentado neste relatório, uma saída do terminal que comprove descoberta de usuário/senha ou autenticação bem-sucedida pelo teste automatizado.

Portanto, o registro correto é:
- Acesso ao DVWA e tela de login: **concluído e evidenciado**.
- Tentativa HTTP com Medusa: **relatada como realizada pelo autor**.
- Descoberta de credencial pelo Medusa: **não afirmada por esta evidência**.

## 4. Mitigações a avaliar

- Limitação de tentativas por conta e origem.
- Atrasos progressivos e bloqueio temporário.
- Mensagens de erro que não revelem se o usuário existe.
- Proteção contra automação abusiva.
- Registro, monitoramento e alertas de autenticação.
- MFA quando aplicável.

**Conclusão:** a etapa de acesso ao DVWA está documentada com a captura da tela de login. O comando de teste HTTP informado também foi registrado. O relatório não atribui ao Medusa uma descoberta de credenciais que não esteja demonstrada na evidência disponível.
