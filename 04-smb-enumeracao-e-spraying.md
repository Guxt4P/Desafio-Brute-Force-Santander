# 04 – Enumeração SMB e Password Spraying

## Objetivo

Identificar informações disponibilizadas pelo serviço SMB e compreender o risco de políticas de autenticação fracas.

## Reconhecimento

```bash
nmap -sV -p 139,445 IP_DO_ALVO
```

## Enumeração com Enum4linux

```bash
enum4linux -a IP_DO_ALVO | tee outputs/enum4linux-lab.txt
```

A opção `-a` solicita uma enumeração abrangente. A quantidade de informações retornadas depende da configuração do serviço.

Analise com cuidado:
- nomes de usuários e grupos expostos;
- compartilhamentos anunciados;
- possibilidade de sessão anônima;
- informações do sistema;
- permissões efetivamente concedidas.

Não conclua que um compartilhamento permite leitura ou escrita sem validar essa permissão.

## Verificação de compartilhamentos

```bash
smbclient -L //IP_DO_ALVO -N
```

O parâmetro `-N` tenta uma sessão sem solicitar senha. Se o laboratório exigir autenticação, use uma conta de teste criada para esse fim:

```bash
smbclient -L //IP_DO_ALVO -U usuario_de_teste
```

## Password Spraying – conceito e demonstração controlada

Password Spraying consiste em testar uma senha de teste contra várias contas, em vez de testar muitas senhas em uma única conta. Em ambientes reais, isso pode causar bloqueios ou violar políticas. Faça a demonstração apenas com contas fictícias/descartáveis no laboratório, com autorização e poucas tentativas.

Exemplo de comando Medusa para o laboratório, usando as listas pequenas fornecidas:

```bash
medusa -h IP_DO_ALVO -U wordlists/smb_user.txt -P wordlists/senhas_spray.txt -M smbnt -t 1 -f
```

O suporte ao módulo e o comportamento dependem da versão instalada do Medusa e do serviço SMB do alvo. Consulte `medusa -M` e a ajuda local antes de executar. Não use contra redes externas.

## Registro

- Serviço/versão SMB:
- Usuários ou grupos observados:
- Compartilhamentos anunciados:
- Acesso anônimo permitido?:
- Resultado de validação:
- Password Spraying executado?:
- Resultado real:

Salve as saídas reais em `outputs/` e remova informações sensíveis antes de publicar.
