# SOC N1 Labs

Repositório de estudos práticos voltados à preparação para oportunidades de entrada em **SOC N1 / Security Operations**.

Este espaço será atualizado conforme os laboratórios forem realmente executados. Cada prática deve conter objetivo, ambiente, procedimento, evidências, análise e conclusão. Não serão registrados resultados fictícios nem atividades apenas planejadas como concluídas.

## Trilha de laboratórios

| ID | Laboratório | Status |
|---|---|---|
| SOC-001 | Introdução à análise de logs e eventos | Planejado |
| SOC-002 | Investigação de tentativas de autenticação | Planejado |
| SOC-003 | Fundamentos de análise de tráfego de rede | Planejado |
| SOC-004 | Triagem de alerta simulado e registro de incidente | Planejado |
| SOC-005 | Consultas e investigação básica em ferramenta SIEM | Planejado |

## Estrutura prevista

```text
labs-soc-n1/
├── README.md
├── SOC-001-log-analysis/
│   └── README.md
├── SOC-002-authentication-events/
│   └── README.md
├── SOC-003-network-traffic/
│   └── README.md
├── SOC-004-alert-triage/
│   └── README.md
└── templates/
    └── incident-report.md
```

As pastas de cada laboratório serão criadas quando a respectiva prática começar.

## Modelo de documentação

Para cada exercício, registrar:

1. **Objetivo:** qual habilidade será praticada.
2. **Cenário:** contexto e origem dos dados utilizados.
3. **Ambiente:** sistema operacional, ferramentas e versões.
4. **Procedimento:** passos reproduzíveis.
5. **Evidências:** consultas, comandos, capturas ou trechos de log sem dados sensíveis.
6. **Análise:** o que foi observado e quais hipóteses foram consideradas.
7. **Conclusão:** resultado, limitações e próximos passos.

## Regras de segurança

- Utilizar somente laboratórios próprios, ambientes autorizados e dados de treinamento.
- Não publicar senhas, tokens, chaves, dados pessoais ou logs sensíveis.
- Anonimizar endereços e identificadores quando necessário.
- Não executar testes contra sistemas de terceiros sem autorização explícita.
- Diferenciar fatos observados de hipóteses durante a análise.

## Objetivo de aprendizagem

Desenvolver gradualmente competências de monitoramento, triagem, investigação inicial, documentação e escalonamento de eventos de segurança, alinhadas às atividades de um analista SOC N1.
