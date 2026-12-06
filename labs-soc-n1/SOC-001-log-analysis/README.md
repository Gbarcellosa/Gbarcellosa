# SOC-001 — Primeira análise de eventos de autenticação no Windows

**Status: roteiro planejado — ainda não executado.**

## Objetivo

Praticar a leitura inicial de eventos de autenticação do Windows e aprender a separar observações, hipóteses e conclusões durante uma triagem SOC N1.

## Ambiente

- Windows 10 ou Windows 11 em máquina própria.
- Visualizador de Eventos (eventvwr.msc).
- PowerShell.
- Conta local autorizada no próprio computador.

## Eventos de referência

- **4624:** uma sessão foi iniciada com êxito.
- **4625:** falha ao iniciar sessão.

O significado e os campos disponíveis dependem do tipo de logon e da configuração de auditoria do Windows. Um evento isolado não comprova comprometimento.

## Procedimento

1. Abra o Visualizador de Eventos.
2. Navegue até **Logs do Windows → Segurança**.
3. Localize eventos 4624 e 4625 disponíveis no período recente.
4. Registre horário, Event ID, tipo de logon e campos relevantes, sem copiar nomes de usuário, IPs públicos ou outros dados pessoais para o repositório.
5. Compare os eventos em uma pequena linha do tempo.
6. Avalie se há contexto suficiente para classificar o evento ou se seria necessário escalonamento.

### Consulta opcional no PowerShell

Execute em uma sessão autorizada. A leitura do log de Segurança pode exigir permissões elevadas.

\`\`\`powershell
$inicio = (Get-Date).AddDays(-1)

Get-WinEvent -FilterHashtable @{
    LogName   = 'Security'
    Id        = 4624, 4625
    StartTime = $inicio
} -MaxEvents 50 |
Select-Object TimeCreated, Id, ProviderName, Message
\`\`\`

Antes de compartilhar qualquer saída, remova ou anonimize nomes de usuário, nomes de máquina, domínios, endereços IP e outros identificadores.

## Perguntas para análise

- Existem falhas de autenticação próximas umas das outras?
- Há eventos de sucesso próximos às falhas?
- O tipo de logon é esperado para o contexto da máquina?
- O registro contém origem ou processo que ajude a contextualizar o evento?
- Quais informações ainda faltam para concluir a triagem?

## Registro dos resultados

Preencha somente depois de executar o laboratório:

- **Data da execução:**
- **Ambiente e versão do Windows:**
- **Quantidade de eventos revisados:**
- **Observações confirmadas:**
- **Hipóteses que precisam de validação:**
- **Limitações encontradas:**
- **O que aprendi:**
- **Próximo passo:**

## Critério de conclusão

O laboratório estará concluído quando houver evidência anonimizada da consulta, uma linha do tempo simples e uma análise que diferencie fatos observados de hipóteses.

## Cuidados

- Trabalhe somente no seu próprio computador ou em ambiente com autorização.
- Não tente acessar contas ou sistemas de terceiros.
- Não publique logs brutos ou dados pessoais.
- Não conclua que houve ataque apenas pela presença de eventos 4625.
