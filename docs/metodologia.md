# Metodologia — Quyro Flow

## Fluxo de entrega

1. Demanda nasce como Issue
2. Issue recebe prioridade e responsável
3. Dev cria uma branch a partir da `develop`
4. Dev implementa a solução
5. Dev abre Pull Request para `develop`
6. GitHub Actions valida build, lint e testes
7. Outro dev ou CTO revisa o PR
8. Produto/QA valida a entrega
9. Merge é feito em `develop`
10. Quando aprovado para entrega, `develop` vai para `main`

## Status do quadro

- Backlog
- Ready
- Doing
- Code Review
- QA Interno
- Cliente valida
- Done

## Responsabilidades

### Produto/Operações

- Define objetivo da demanda
- Define prioridade
- Escreve critérios de aceite
- Valida se a entrega atende ao escopo

### CTO/Tech Lead

- Define abordagem técnica
- Quebra demandas técnicas quando necessário
- Revisa PRs críticos
- Garante boas práticas

### Dev

- Pega issue priorizada
- Cria branch
- Implementa
- Abre PR
- Responde feedbacks do review

### Cliente/CEO

- Valida fluxo e regra de negócio
- Não revisa código