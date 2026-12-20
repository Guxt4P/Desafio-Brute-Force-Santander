# 05 – Análise técnica e medidas de mitigação

## Brute Force x Password Spraying

- **Brute Force:** testa várias combinações de senha contra uma conta ou serviço.
- **Password Spraying:** testa uma ou poucas senhas contra várias contas.
- **Enumeração:** coleta informações sobre serviços, usuários, grupos e recursos disponíveis.

## Riscos observáveis

A exposição de informações de usuários e compartilhamentos pode facilitar etapas posteriores de um ataque. Senhas fracas, autenticação sem MFA, serviços desatualizados e ausência de limitação de tentativas aumentam a superfície de risco.

## Recomendações defensivas

| Risco | Medida de mitigação |
|---|---|
| Senhas fracas ou reutilizadas | Política de senhas robustas e exclusivas; uso de gerenciador |
| Tentativas repetidas | Rate limiting, atrasos progressivos e bloqueio proporcional |
| Ausência de MFA | Habilitar autenticação multifator |
| Enumeração SMB excessiva | Restringir sessões anônimas e acesso a compartilhamentos |
| Permissões excessivas | Aplicar menor privilégio e revisar ACLs |
| Serviços antigos | Atualizar, desativar serviços desnecessários e segmentar a rede |
| Falta de visibilidade | Centralizar logs e alertar sobre padrões anormais |

## Conclusão

O exercício permite relacionar reconhecimento, enumeração e testes de autenticação com riscos concretos de segurança. A principal aprendizagem é que a segurança não depende apenas da força da senha: também exige configuração adequada dos serviços, controle de acesso, monitoramento e resposta a tentativas suspeitas.

## Reflexão pessoal

Preencha com suas próprias observações:
- Qual etapa exigiu mais atenção?
- Qual ferramenta foi mais útil e por quê?
- Que configuração insegura foi observada no laboratório?
- Que medida defensiva teria maior impacto naquele cenário?
