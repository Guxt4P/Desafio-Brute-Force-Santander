# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto de estudo baseado no desafio do Bootcamp Santander – Cibersegurança do Zero à Prática (DIO). O laboratório aborda reconhecimento, enumeração e testes controlados de autenticação em serviços FTP, aplicação web DVWA e SMB.

> **Aviso ético:** execute os procedimentos somente em máquinas virtuais próprias, isoladas e com autorização explícita. Não utilize os comandos contra endereços, contas ou serviços de terceiros.

## Objetivos

- Preparar um laboratório isolado com Kali Linux e Metasploitable 2.
- Identificar serviços expostos com Nmap.
- Entender Brute Force e Password Spraying.
- Criar pequenas wordlists para fins didáticos.
- Estudar enumeração SMB com Enum4linux e validação com SMBClient.
- Documentar resultados e propor medidas de mitigação.

## Ambiente de laboratório

| Componente | Configuração |
|---|---|
| Máquina atacante | Kali Linux |
| Máquina vulnerável | Metasploitable 2 |
| Virtualização | Oracle VirtualBox |
| Rede | Host-Only / rede isolada |
| Ferramentas | Nmap, Medusa, Enum4linux, SMBClient, cliente FTP |
| Alvo | IP privado da VM vulnerável |

**Importante:** descubra o IP real da sua VM no seu laboratório. Nos exemplos, substitua `IP_DO_ALVO` pelo endereço privado da máquina Metasploitable 2. Não presuma que o IP de outro tutorial será o mesmo.

## Estrutura do repositório

```text
Desafio-Brute-Force-Santander-DIO/
├── images/
│   └── README.md
├── outputs/
│   └── README.md
├── wordlists/
│   ├── user.txt
│   ├── pass.txt
│   ├── smb_user.txt
│   └── senhas_spray.txt
├── docs/
│   ├── 01-ambiente-e-reconhecimento.md
│   ├── 02-ftp-medusa.md
│   ├── 03-dvwa.md
│   ├── 04-smb-enumeracao-e-spraying.md
│   └── 05-analise-e-mitigacao.md
└── README.md
```

## 1. Preparação e reconhecimento

Configure as duas VMs em uma rede Host-Only. Confirme que o Kali alcança somente o alvo de laboratório. Consulte `docs/01-ambiente-e-reconhecimento.md`.

Exemplo de reconhecimento, após definir o IP privado do alvo:

```bash
nmap -sV -sC -oN outputs/nmap-inicial.txt IP_DO_ALVO
```

## 2. Cenário FTP

O roteiro de FTP está em `docs/02-ftp-medusa.md`. As wordlists pequenas deste repositório são exemplos didáticos. Ajuste-as somente para as contas de teste existentes no seu laboratório.

Exemplo de execução restrita ao laboratório:

```bash
medusa -h IP_DO_ALVO -U wordlists/user.txt -P wordlists/pass.txt -M ftp -t 1 -f
```

Depois, valide manualmente a credencial de laboratório identificada. Registre a saída real e não copie resultados de terceiros como se fossem seus.

## 3. Cenário Web – DVWA

O roteiro está em `docs/03-dvwa.md`. A DVWA deve estar instalada no ambiente vulnerável e acessível somente pela rede isolada. Documente o nível de segurança selecionado, os parâmetros do formulário e a evidência de autenticação.

## 4. Cenário SMB

O roteiro está em `docs/04-smb-enumeracao-e-spraying.md`. Inclui enumeração com Enum4linux, análise dos compartilhamentos e verificação com SMBClient. O Password Spraying deve ser demonstrado apenas com uma senha de teste e poucas contas controladas, respeitando o escopo do laboratório.

## 5. Evidências e resultados

- Coloque capturas de tela próprias em `images/`.
- Salve saídas reais dos comandos em `outputs/`.
- Remova senhas pessoais, tokens e dados que não devam ser publicados.
- Não declare uma autenticação como bem-sucedida sem ter observado e registrado a resposta.
- Se uma etapa não foi executada, marque-a como **não executada**.

Os diretórios `images/` e `outputs/` contêm instruções para adicionar suas evidências. Não há resultados fictícios neste projeto.

## Conclusão

O laboratório demonstra por que serviços expostos, credenciais fracas, enumeração excessiva e ausência de limitação de tentativas aumentam o risco de comprometimento. A prática deve ser acompanhada de controles defensivos, como senhas fortes, MFA, limitação de tentativas, atualização de serviços, segmentação de rede e monitoramento de logs.

## Referências

- Repositório de referência do desafio: https://github.com/ErickWL/Cybersecurity-Bootcamp-Santander-DIO-Desafio-Brute-force
- Medusa: https://github.com/jmk-foofus/medusa
- Nmap Reference Guide: https://nmap.org/book/man.html
- DVWA: https://github.com/digininja/DVWA
- Metasploitable 2: https://docs.rapid7.com/metasploit/metasploitable-2/
- Enum4linux: https://github.com/CiscoCXSecurity/enum4linux
