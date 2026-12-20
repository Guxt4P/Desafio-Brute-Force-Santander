# 01 – Ambiente e reconhecimento

## Objetivo

Montar um ambiente de prática isolado e identificar os serviços disponibilizados pela máquina vulnerável.

## Topologia

- Kali Linux: máquina de análise.
- Metasploitable 2: máquina vulnerável destinada a laboratório.
- VirtualBox: adaptador Host-Only nas duas máquinas.

Não utilize modo Bridge nem exponha a VM vulnerável à internet. Confirme o endereço IP dentro do próprio laboratório.

## Verificação de conectividade

No Kali:

```bash
ip addr
ping -c 4 IP_DO_ALVO
```

Se não houver resposta, revise o adaptador Host-Only e a configuração de rede das VMs.

## Varredura de serviços

```bash
nmap -sV -sC -oN outputs/nmap-inicial.txt IP_DO_ALVO
```

- `-sV`: tenta identificar versões dos serviços.
- `-sC`: executa scripts padrão do Nmap.
- `-oN`: salva a saída em formato legível.

Registre no relatório os serviços realmente encontrados, suas portas e versões. Não copie resultados de outro laboratório.

## Registro

- IP do Kali: preencher após verificar.
- IP da VM vulnerável: preencher após verificar.
- Data do teste: preencher.
- Portas/serviços observados: preencher com a saída real do Nmap.
