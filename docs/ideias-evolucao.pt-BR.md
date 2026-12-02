# Ideias de Evolução — DataPilot

Registro de direção estratégica anotado em **02/12/2026**, para retomar o projeto quando o **Golfinho Gestão** estiver mais consolidado.

## Visão: unir Engenharia de Dados + Analytics/BI no mesmo fluxo

Em vez de escolher apenas um caminho, o `DataPilot` pode evoluir integrando **duas camadas complementares** que conectam a rotina de BI/Dados com engenharia de software de produção:

### Camada 1 — Engenharia de Dados (fundação confiável)
- **Pipeline de ingestão e validação:** padronizar entrada de dados (tipos, datas, valores monetários, nulos, duplicidades) com relatórios claros de qualidade de dados antes de carregar.
- **Modelagem analítica (Star Schema no PostgreSQL):** separar tabelas fato (vendas/movimentos) e dimensões (tempo, produto, categoria, canal/região) para consultas rápidas e métricas consistentes.
- **Qualidade e testes automatizados:** suíte cobrindo regras de negócio, integridade de agregações e regressões do pipeline, garantindo que o cálculo permaneça 100% determinístico em SQL/Python.
- **Atualização agendada (ETL):** rotina reproduzível (ex.: GitHub Actions ou job agendado) para demonstrar operação contínua de dados.

### Camada 2 — Analytics / BI Self-Service (valor imediato para quem usa)
- **Upload de CSV/Excel próprio pelo usuário:** além da base de demonstração padrão, permitir que qualquer pessoa suba sua própria planilha de vendas/operação.
- **Mapeamento guiado de colunas:** detectar automaticamente (ou deixar o usuário confirmar) colunas de data, valor, categoria e produto, passando o arquivo pelo mesmo pipeline de validação da Camada 1.
- **KPIs determinísticos + explicação em linguagem natural:** calcular indicadores, comparativos de período e anomalias em Python/SQL e usar a IA apenas para explicar os números validados em português claro (sem inventar cálculos).

## Ordem sugerida ao retomar
1. Revisar o estado atual do schema SQL, pipeline e testes existentes (`sql/`, `src/`, `tests/`).
2. Consolidar o contrato de entrada e validações de qualidade de dados (Camada 1).
3. Implementar o fluxo de upload de CSV/Excel com mapeamento simples conectado às mesmas funções de cálculo (Camada 2).
4. Atualizar a demo publicada na Vercel e a documentação (`readme.MD` / `README.en.md`).
