# 03 – Teste de autenticação na DVWA

## Objetivo

Estudar a segurança de um formulário de login em uma aplicação intencionalmente vulnerável.

## Preparação

Instale e execute a DVWA somente em uma VM/rede de laboratório. Consulte a documentação oficial: https://github.com/digininja/DVWA

Acesse a aplicação pelo endereço privado da VM, por exemplo:

```text
http://IP_DO_ALVO/dvwa/
```

O caminho pode variar conforme a instalação.

## Procedimento

1. Acesse a DVWA pelo navegador do Kali.
2. Faça a configuração inicial conforme a documentação da aplicação.
3. Entre com uma conta criada especificamente para o laboratório.
4. Abra a seção de Brute Force.
5. Anote o nível de segurança selecionado (Low, Medium, High ou Impossible).
6. Observe os campos, parâmetros HTTP, respostas e mecanismos de defesa.
7. Faça testes somente com credenciais de laboratório e escopo autorizado.

A implementação do desafio pode variar entre versões da DVWA. Não presuma que os mesmos parâmetros, cookies ou respostas serão iguais em todas as instalações.

## Registro dos resultados

- Versão da DVWA:
- Nível de segurança:
- Conta de teste:
- Comportamento observado:
- Mecanismo de proteção identificado:
- Resultado real:

## Evidências

Adicione capturas próprias em `images/`. Oculte cookies de sessão, tokens e quaisquer credenciais antes de publicar.
