# Financial Control Platform - TODO

## Banco de Dados & Backend
- [x] Schema: tabela `budget_settings` (percentagens por categoria por usuário)
- [x] Schema: tabela `monthly_income` (renda mensal por mês/ano)
- [x] Schema: tabela `expenses` (gastos individuais com data, categoria, nome, valor, mês, ano)
- [x] Migração do banco de dados (pnpm db:push)
- [x] tRPC: procedures para budget_settings (get/upsert)
- [x] tRPC: procedures para monthly_income (get/upsert por mês)
- [x] tRPC: procedures para expenses (list, add, delete, import CSV)
- [x] tRPC: procedure para summary por mês (totais por categoria)

## Aba 1 - Dashboard Principal
- [x] Seletor de mês/ano (navegação entre meses)
- [x] Campo para inserir renda do mês
- [x] Cards de distribuição automática (valor previsto por categoria)
- [x] Cards de acompanhamento: gasto, previsto, % utilizado, % total gasto
- [x] Seletor de categoria para detalhamento
- [x] Tabela de gastos individuais por categoria selecionada
- [x] Indicador visual de progresso por categoria (barra de progresso)

## Aba 2 - Configuração de Orçamento
- [x] Sliders interativos para cada uma das 6 categorias
- [x] Validação em tempo real (soma = 100%)
- [x] Gráfico donut com distribuição percentual
- [x] Botão Resetar valores (padrões)
- [x] Botão Salvar configuração
- [x] Persistência das configurações no banco

## Aba 3 - Importação CSV
- [x] Área de upload de arquivo CSV (drag & drop)
- [x] Validação do formato CSV (Data, Categoria, Nome, Valor)
- [x] Preview dos dados antes de confirmar importação
- [x] Processamento e lançamento automático no dashboard
- [x] Feedback de sucesso/erro por linha
- [x] Download de template CSV de exemplo

## Layout & Design
- [x] Tema dark elegante (inspirado em fintech)
- [x] Paleta de cores: fundo escuro, acentos em verde
- [x] DashboardLayout com sidebar de navegação
- [x] Responsividade mobile
- [x] Animações suaves nas transições
- [x] Ícones por categoria

## Autenticação
- [x] Login via Manus OAuth
- [x] Proteção de rotas (todas as abas requerem autenticação)
- [x] Exibição do nome do usuário logado

## Testes
- [x] Testes Vitest para procedures de budget_settings
- [x] Testes Vitest para procedures de expenses
- [x] Testes Vitest para lógica de importação CSV
- [x] Testes Vitest para procedure clearMonth

## Bugs
- [x] Login retorna para tela inicial: verifySession rejeita name vazio no JWT payload
- [x] Login não funciona em webview iOS: cookie SameSite=None bloqueado pelo WKWebView
- [x] Bug: campo de renda mensal converte "7500" para R$ 7,50 (trata como centavos) — deve salvar como R$ 7.500,00
- [x] Bug persistente: campo de renda ainda salva "7500" como R$ 7,50 — causa: sem unique constraint em monthly_income, upsert criava duplicatas e getMonthlyIncome retornava o primeiro registro antigo. Corrigido com uniqueIndex(userId, month, year) + dedup das linhas antigas.
- [x] Bug: alterações de % na Aba 2 (Orçamento) não refletem na Aba 1 (Dashboard) — corrigido com utils.budget.getSettings.invalidate() no onSuccess da mutation
- [x] Bug crítico: salvar percentagens na Aba 2 não persiste — causa: budget_settings sem unique constraint em userId, upsert criava duplicatas e getBudgetSettings retornava o primeiro registro (padrões). Corrigido com uniqueIndex(userId) + dedup das linhas antigas + migração aplicada.
- [x] Melhoria: remover seletor de mês/ano da Aba 3 — sistema extrai mês/ano automaticamente da coluna Data de cada linha do CSV
- [x] Melhoria: aceitar arquivos .xlsx na Aba 3 além de .csv — instalado pacote xlsx, criado parseXlsxRows no csvParser, UI atualizada para aceitar .csv/.xlsx/.xls
- [x] Seção de detalhamento por categoria no Dashboard: seletor de categoria abaixo dos cards
- [x] Tabela de gastos individuais da categoria selecionada no mês atual
- [x] Botão de excluir gasto individual (com confirmação)
- [x] Botão de editar valor de um gasto individual (inline ou modal)
- [x] Botão de adicionar gasto manual dentro da seção de detalhamento
- [x] tRPC: procedure deleteExpense (por id, protegida por userId)
- [x] tRPC: procedure updateExpense (editar nome e valor, protegida por userId)
- [x] Adicionar confirmação antes de excluir gasto individual (AlertDialog) na seção de detalhamento

## Nova Aba Dashboard (Gráficos Analíticos)
- [x] Renomear aba "Dashboard" para "Categorias" na sidebar e nas rotas
- [x] Criar nova aba "Dashboard" acima de "Categorias" com rota / (página inicial)
- [x] tRPC: procedure getAnnualData — gastos mensais por categoria para um ano inteiro
- [x] Gráfico de linha: gastos por categoria ao longo dos meses (seletor de categoria)
- [x] Gráfico de barras: gastos totais mensais ao longo do ano
- [x] Gráfico de área: evolução da renda vs gastos totais mês a mês
- [x] Gráfico de barras empilhadas: gastos por categoria mês a mês
- [x] Gráfico de donut: distribuição de gastos por categoria no ano todo
- [x] Card de KPIs: renda total, gastos totais, economia total, mês mais caro
- [x] Seletor de ano para todos os gráficos
- [x] Melhoria: excluir categoria "Liberdade Financeira" (investimentos) da soma de gastos no gráfico Renda vs Gastos
- [x] Bug visual: textos de referência (eixos/labels) dos gráficos em preto sobre fundo escuro — corrigido para #cbd5e1 (branco suave)

## Subcategorias
- [x] Constantes: criar SUBCATEGORY_MAP em shared/categories.ts com todas as 6 categorias e suas subcategorias
- [x] Schema: adicionar coluna `subcategory` (varchar, nullable) na tabela `expenses`
- [x] Migração: pnpm db:push para aplicar a nova coluna
- [x] tRPC: atualizar addExpense e importCsv para aceitar subcategory
- [x] tRPC: atualizar updateExpense para aceitar subcategory
- [x] tRPC: atualizar getExpenses para retornar subcategory
- [x] csvParser: adicionar coluna Subcategoria entre Categoria e Nome no parser CSV/XLSX
- [x] Aba Categorias: accordion por subcategoria (agrupa gastos por subcategoria, expande/recolhe)
- [x] Aba Categorias: edição inline de nome, valor e subcategoria dentro do accordion
- [x] Aba Categorias: botão de adicionar gasto com subcategoria pré-selecionável
- [x] Dashboard: novo painel "Análise por Categoria" com seletor de categoria
- [x] Dashboard: gráfico de linha — valor gasto na categoria ao longo dos meses
- [x] Dashboard: gráfico de barras agrupadas — orçado vs realizado por mês
- [x] Dashboard: gráfico de donut — distribuição das subcategorias dentro da categoria
- [x] Botão "Limpar mês": apagar todos os gastos do mês selecionado com confirmação via AlertDialog (procedure tRPC clearMonth)
- [x] Dashboard analítico: adicionar seletor de mês no painel "Análise por Categoria" para filtrar os 3 gráficos de detalhe (tendência mensal, orçado vs realizado, donut de subcategorias) por mês específico

## Parcelas e Compromissos Futuros

- [ ] Schema: adicionar installment_current, installment_total, installment_group_id na tabela expenses
- [ ] Schema: criar tabela recurring_fixed_costs (id, userId, label, amount, active)
- [ ] DB helpers: getInstallmentGroup, createExpenseWithInstallments, getUpcomingInstallments, getFutureCommitments
- [ ] tRPC: procedure expenses.createWithInstallments (gera todas as parcelas, protecção contra duplicidade por installment_group_id + month + year)
- [ ] tRPC: CRUD para recurring_fixed_costs (list, upsert, delete)
- [ ] tRPC: procedure analytics.getFutureCommitments (parcelas futuras + despesas fixas por mês)
- [ ] UI: coluna "Parcela" na tabela de gastos (exibe "única", "X/Y")
- [ ] UI: formulário de adicionar/editar gasto — campo Parcela (única ou parcelado X/Y)
- [ ] UI: gráfico "Compromissos Futuros" no Dashboard com barras empilhadas (parcelas + fixas)
- [ ] UI: painel lateral/modal para gerir despesas fixas recorrentes (condomínio, luz, energia, telefone, etc.)
- [ ] Testes Vitest para createWithInstallments e getFutureCommitments
