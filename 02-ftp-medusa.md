# 02 – Teste controlado de autenticação FTP

## Objetivo

Compreender como uma ferramenta de auditoria pode testar credenciais em um serviço FTP de laboratório.

## Pré-requisitos

- Kali Linux e Metasploitable 2 em rede isolada.
- Serviço FTP ativo na VM de laboratório.
- Wordlists pequenas deste repositório, ajustadas às contas de teste autorizadas.

## Reconhecimento do serviço

```bash
nmap -sV -p 21 IP_DO_ALVO
```

Registre a identificação do serviço apresentada pelo Nmap. A versão pode variar conforme a imagem utilizada.

## Teste com Medusa

```bash
medusa -h IP_DO_ALVO -U wordlists/user.txt -P wordlists/pass.txt -M ftp -t 1 -f
```

- `-h`: host de laboratório.
- `-U`: arquivo com usuários de teste.
- `-P`: arquivo com senhas de teste.
- `-M ftp`: módulo FTP.
- `-t 1`: limita a uma tarefa paralela.
- `-f`: encerra após encontrar uma credencial válida.

Execute somente no alvo isolado e com listas pequenas. Não amplie a lista nem direcione o teste a sistemas externos.

## Validação manual

Se o teste identificar uma credencial de laboratório, valide-a com o cliente FTP:

```bash
ftp IP_DO_ALVO
```

Informe a credencial de teste no prompt interativo. Registre a mensagem apresentada, sem publicar senhas reutilizadas ou pessoais.

## Evidências a adicionar

- Captura do reconhecimento da porta 21.
- Captura da execução do Medusa, ocultando credenciais quando necessário.
- Captura da validação manual.
- Saída textual real, se disponível.

## Resultado observado

Preencha após executar:

- Serviço identificado:
- Teste realizado:
- Resultado real:
- Observações:
