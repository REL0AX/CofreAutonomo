# Cofre Autônomo — Arquivo Mestre de Início

## Visão do projeto

O **Cofre Autônomo** é um software pessoal para gerir o meu próprio dinheiro com foco em:

1. **proteger caixa**
2. **render melhor o dinheiro parado**
3. **automatizar aportes e alocação**
4. **comparar retorno líquido real**
5. **evitar decisões impulsivas**
6. **manter um laboratório opcional de risco pequeno**

Esse projeto **não é um bot de trade**.
Ele é uma **tesouraria pessoal automatizada**, criada para:

- organizar capital
- reduzir desperdício financeiro
- melhorar retorno líquido
- transformar disciplina em patrimônio

---

## Objetivo principal

Construir um app privado que responda, de forma objetiva:

- Onde meu dinheiro deve ficar hoje?
- Qual opção rende mais **líquido**, dado prazo e liquidez?
- Quanto devo manter em caixa, reserva e longo prazo?
- Quanto estou deixando de ganhar por ineficiência?
- Quanto posso alocar em risco sem machucar meu patrimônio?

---

## Filosofia do produto

### O que o sistema deve fazer

- ser simples
- ser confiável
- ser privado
- ser útil no dia a dia
- evitar complexidade desnecessária
- sugerir regras, não palpites

### O que o sistema não deve fazer

- prever mercado
- operar como day trade
- depender de notícia
- usar IA para “adivinhar” preço
- misturar patrimônio principal com apostas agressivas

---

## Tese central

Com pouco capital, enriquecer não vem de “achar o trade genial”.
Vem de:

- não deixar dinheiro parado
- escolher melhor entre produtos
- respeitar liquidez necessária
- aportar com constância
- rebalancear com disciplina
- limitar a parte agressiva do capital

---

## MVP

O MVP precisa ter apenas 5 módulos.

### 1. Painel de patrimônio
Mostrar:

- patrimônio total
- caixa disponível
- reserva imediata
- valor investido
- rendimento acumulado
- aporte do mês
- meta mensal de aporte

### 2. Comparador líquido real
Entrada:

- valor
- prazo
- necessidade de liquidez
- perfil do dinheiro (`caixa`, `reserva`, `prazo`, `longo_prazo`)

Saída:

- lista ordenada das melhores opções
- retorno bruto
- imposto estimado
- taxas estimadas
- retorno líquido
- retorno real estimado
- observação de risco e liquidez

### 3. Regra de alocação
O sistema recebe um aporte e responde:

- quanto vai para caixa
- quanto vai para reserva
- quanto vai para longo prazo
- quanto pode ir para risco controlado

### 4. Alertas
Gerar alertas para:

- dinheiro parado acima do limite
- vencimento próximo
- excesso de concentração
- aporte do mês não realizado
- desvio da política de alocação

### 5. Laboratório opcional
Área separada e pequena para testar uma estratégia simples, com regras travadas.

Regras:

- nunca mais que 5% do patrimônio total
- nunca misturar com caixa/reserva
- nunca operar sem limite de risco definido
- sem alavancagem
- sem microcap
- sem day trade como base do projeto

---

## Política inicial de alocação

Usar como padrão inicial:

- **50% a 70%**: caixa + reserva + pós-fixado seguro
- **20% a 40%**: crescimento de longo prazo
- **0% a 5%**: laboratório opcional

### Perfis internos do dinheiro

#### Caixa imediato
Dinheiro de uso rápido.

Objetivo:
- liquidez máxima
- segurança máxima

#### Reserva
Dinheiro para imprevisto.

Objetivo:
- liquidez alta
- oscilação muito baixa
- retorno razoável

#### Prazo definido
Dinheiro com horizonte conhecido.

Objetivo:
- buscar melhor líquido dentro do prazo
- respeitar vencimento
- minimizar imposto e fricção

#### Longo prazo
Dinheiro de formação patrimonial.

Objetivo:
- acumulação automática
- rebalanceamento periódico
- pouca interferência manual

#### Laboratório
Dinheiro de experimento.

Objetivo:
- aprendizado
- teste de hipótese
- risco estritamente limitado

---

## Regras do motor de decisão

### Regra 1 — Caixa mínimo
Sempre manter um valor mínimo em caixa.

Exemplo:
- `caixa_minimo = despesas_30_dias`

### Regra 2 — Reserva alvo
Sempre manter reserva em produto seguro e líquido.

Exemplo:
- `reserva_alvo = despesas_6_meses`

### Regra 3 — Aporte novo
Todo aporte entra e segue esta ordem:

1. preencher caixa mínimo
2. preencher reserva alvo
3. completar alocação de longo prazo
4. enviar excedente para laboratório somente se todas as regras anteriores estiverem satisfeitas

### Regra 4 — Laboratório travado
Laboratório só pode receber capital se:

- caixa >= caixa mínimo
- reserva >= reserva alvo
- aporte do mês foi realizado
- patrimônio do laboratório <= 5% do patrimônio total

### Regra 5 — Nada de palpite
Todas as sugestões precisam sair de:

- política definida
- comparação líquida
- horizonte de prazo
- necessidade de liquidez

Nunca de “achar” que um ativo vai subir.

---

## Produtos iniciais que o comparador deve suportar

### Renda fixa / caixa
- Tesouro Selic
- CDB com liquidez diária
- CDB com vencimento
- LCI/LCA
- conta remunerada

### Longo prazo
- ETF amplo de ações
- ETF de renda fixa

### Laboratório opcional
- ativo definido manualmente pelo usuário
- com limite de capital e perda

---

## Fórmulas principais

### 1. Juros compostos básicos
```ts
valorFinal = principal * (1 + taxaPeriodo) ** numeroPeriodos
```

### 2. Retorno bruto
```ts
retornoBruto = valorFinal - principal
```

### 3. Imposto estimado
```ts
imposto = retornoBruto * aliquotaIR
```

### 4. Retorno líquido
```ts
retornoLiquido = retornoBruto - imposto - taxas
```

### 5. Retorno real estimado
```ts
retornoReal = ((1 + retornoLiquidoPercentual) / (1 + inflacaoEsperada)) - 1
```

### 6. Percentual por classe
```ts
percentualClasse = valorClasse / patrimonioTotal
```

### 7. Desvio de política
```ts
desvio = percentualAtual - percentualAlvo
```

---

## Tabela de entidades do sistema

### UserSettings
```ts
{
  nome: string
  moeda: 'BRL'
  caixaMinimo: number
  reservaAlvo: number
  percentualLongoPrazoAlvo: number
  percentualLaboratorioMaximo: number
  inflacaoEsperadaAnual: number
}
```

### Account
```ts
{
  id: string
  nome: string
  tipo: 'conta_corrente' | 'corretora' | 'tesouraria'
  saldoAtual: number
}
```

### ProductOption
```ts
{
  id: string
  nome: string
  categoria: 'tesouro_selic' | 'cdb_liquidez' | 'cdb_prazo' | 'lci_lca' | 'etf_renda_fixa' | 'etf_acoes' | 'conta_remunerada' | 'laboratorio'
  liquidez: 'imediata' | 'diaria' | 'no_vencimento' | 'mercado'
  taxaBrutaAnual: number
  taxaAdministracaoAnual?: number
  vencimentoDias?: number
  isentoIR?: boolean
  observacoes?: string
}
```

### AllocationRule
```ts
{
  id: string
  nome: string
  classe: 'caixa' | 'reserva' | 'prazo' | 'longo_prazo' | 'laboratorio'
  percentualAlvo: number
  percentualMinimo?: number
  percentualMaximo?: number
  prioridade: number
}
```

### Contribution
```ts
{
  id: string
  data: string
  valor: number
  origem: 'salario' | 'freelance' | 'lucro' | 'outro'
}
```

### Position
```ts
{
  id: string
  productId: string
  accountId: string
  classe: 'caixa' | 'reserva' | 'prazo' | 'longo_prazo' | 'laboratorio'
  valorAplicado: number
  valorAtual: number
  dataEntrada: string
}
```

### Alert
```ts
{
  id: string
  tipo: 'caixa_ocioso' | 'vencimento' | 'concentracao' | 'aporte_atrasado' | 'desvio_politica'
  severidade: 'info' | 'warning' | 'critical'
  mensagem: string
  resolvido: boolean
  criadoEm: string
}
```

---

## Regras de imposto inicial

Criar o motor já preparado para trabalhar com regra parametrizada.

### Estrutura sugerida
```ts
function obterAliquotaIR(dias: number): number {
  if (dias <= 180) return 0.225
  if (dias <= 360) return 0.20
  if (dias <= 720) return 0.175
  return 0.15
}
```

### Regra de isenção
```ts
function produtoTemIsencaoIR(produto: ProductOption): boolean {
  return Boolean(produto.isentoIR)
}
```

---

## Estrutura visual inicial

### Página 1 — Dashboard
Blocos:

- patrimônio total
- caixa hoje
- reserva atual / alvo
- longo prazo atual / alvo
- laboratório atual / máximo
- rendimento do mês
- aporte do mês
- alertas abertos

### Página 2 — Comparador
Campos:

- valor
- prazo em dias
- liquidez desejada
- classe do dinheiro

Tabela de saída:

- produto
- bruto
- imposto
- taxa
- líquido
- líquido real
- observação

### Página 3 — Aporte
Campos:

- valor do aporte
- origem
- data

Saída:

- sugestão de divisão do aporte
- justificativa por regra

### Página 4 — Alocação
Mostrar:

- porcentagem atual por classe
- porcentagem alvo
- desvio
- ação sugerida

### Página 5 — Laboratório
Mostrar:

- capital alocado
- limite máximo permitido
- resultado acumulado
- risco atual
- status de trava

---

## Stack sugerida

### Front-end
- React
- TypeScript
- Vite
- Tailwind
- TanStack Query
- Zustand ou Context simples

### Back-end
Escolher uma destas duas rotas:

#### Opção simples
- Next.js com server actions / route handlers

#### Opção enxuta separada
- Node.js
- TypeScript
- Fastify
- Zod

### Banco
- SQLite no início
- Prisma como ORM

### Testes
- Vitest
- Testing Library

### Formulários
- React Hook Form
- Zod

### Gráficos
- Recharts

---

## Estrutura inicial de pastas

```txt
/cofre-autonomo
  /src
    /components
    /features
      /dashboard
      /comparator
      /allocation
      /contributions
      /alerts
      /lab
    /lib
      calculations.ts
      allocation.ts
      taxes.ts
      formatters.ts
    /types
      finance.ts
    /data
      mock-products.ts
    /pages
  /prisma
  README.md
```

---

## Funções essenciais para a primeira versão

### calculations.ts
- calcular valor final
- calcular retorno bruto
- calcular retorno líquido
- calcular retorno real
- converter taxa anual para mensal/diária

### taxes.ts
- obter alíquota por prazo
- calcular imposto
- respeitar isenção

### allocation.ts
- calcular caixa faltante
- calcular reserva faltante
- distribuir aporte
- validar limite do laboratório
- medir desvio da política

### comparator.ts
- comparar produtos
- ordenar por retorno líquido
- filtrar por liquidez
- filtrar por prazo
- gerar justificativa textual

### alerts.ts
- gerar alerta de caixa ocioso
- gerar alerta de concentração
- gerar alerta de aporte atrasado
- gerar alerta de desvio de política

---

## Regras de segurança do projeto

### Regras técnicas
- tudo tipado
- cálculos em funções puras
- testes para imposto, retorno e alocação
- nenhuma sugestão sem justificativa
- separar dados mock e regras de negócio

### Regras de produto
- não usar recomendação baseada em hype
- não usar IA para sugerir compra de risco
- não misturar patrimônio principal com laboratório
- toda decisão precisa mostrar o “porquê”

---

## Roadmap enxuto

### Fase 1 — Base
- criar projeto
- modelar tipos
- criar mocks de produtos
- implementar cálculos principais
- implementar dashboard simples

### Fase 2 — Comparador
- montar formulário
- calcular bruto, líquido e real
- ordenar produtos
- exibir justificativas

### Fase 3 — Aporte e política
- registrar aporte
- sugerir alocação
- medir desvio
- gerar alertas

### Fase 4 — Persistência
- Prisma
- SQLite
- salvar aportes, posições, regras e alertas

### Fase 5 — Laboratório opcional
- registrar capital separado
- controlar limite
- dashboard separado

---

## Critérios de sucesso do MVP

O MVP está bom se conseguir:

1. receber um aporte
2. dizer para onde esse dinheiro deve ir
3. comparar pelo menos 4 produtos de forma líquida
4. mostrar patrimônio por classe
5. impedir que o laboratório ultrapasse o limite
6. gerar alertas simples e úteis

---

## O que não fazer agora

- integração com corretora
- open finance
- automação de ordem
- múltiplos usuários
- IA generativa opinando sobre mercado
- app mobile nativo
- sistema de assinatura
- importação bancária complexa

---

## Prompt mestre para usar com Codex

```txt
Você está trabalhando no projeto Cofre Autônomo.

Objetivo do sistema:
Criar uma tesouraria pessoal automatizada para gerir meu próprio dinheiro com foco em proteção de caixa, comparação líquida de produtos, alocação por regra e laboratório opcional de risco pequeno.

Regras fundamentais:
- não criar lógica de trade
- não usar previsão de mercado
- todas as decisões devem sair de regras objetivas
- cálculos financeiros devem ser funções puras e testáveis
- TypeScript estrito
- código simples, legível e modular
- usar Zod para validação quando necessário
- priorizar confiabilidade sobre sofisticação

Quero que você implemente apenas o que eu pedir, sem inventar escopo extra.
Sempre explique rapidamente o que foi alterado.
Sempre preserve a estrutura existente.
Se tocar em cálculo financeiro, crie ou atualize testes.
```

---

## Prompts iniciais prontos para colar no Codex

### Prompt 1 — Bootstrap do projeto
```txt
Crie a base de um projeto React + TypeScript + Vite chamado Cofre Autônomo.
Organize a estrutura em features: dashboard, comparator, allocation, contributions, alerts e lab.
Crie também a pasta lib para regras de negócio e a pasta types para os tipos financeiros.
Use uma arquitetura simples, limpa e fácil de escalar.
```

### Prompt 2 — Tipos principais
```txt
Crie os tipos TypeScript para UserSettings, ProductOption, AllocationRule, Contribution, Position e Alert.
Mantenha os nomes em inglês e os comentários em português.
```

### Prompt 3 — Cálculos financeiros
```txt
Implemente em src/lib/calculations.ts funções puras para:
- calcular juros compostos
- calcular retorno bruto
- calcular retorno líquido
- calcular retorno real
- converter taxa anual em taxa diária e mensal
Crie testes com Vitest cobrindo casos básicos e casos de borda.
```

### Prompt 4 — Imposto
```txt
Implemente em src/lib/taxes.ts a lógica de alíquota regressiva de IR por prazo e o cálculo de imposto sobre retorno.
Permita produtos isentos de IR.
Crie testes automatizados.
```

### Prompt 5 — Comparador
```txt
Implemente um comparador de produtos financeiros que receba valor, prazo, liquidez desejada e inflação esperada.
O comparador deve devolver uma lista ordenada por retorno líquido real estimado.
Cada item precisa trazer justificativa textual curta.
```

### Prompt 6 — Regra de alocação
```txt
Implemente em src/lib/allocation.ts a lógica de distribuição de aporte obedecendo a ordem:
1. caixa mínimo
2. reserva alvo
3. longo prazo
4. laboratório opcional
O laboratório nunca pode ultrapassar o percentual máximo configurado.
Crie testes cobrindo vários cenários.
```

### Prompt 7 — Tela principal
```txt
Crie uma tela de dashboard para o Cofre Autônomo com cartões mostrando:
- patrimônio total
- caixa
- reserva atual e alvo
- longo prazo atual e alvo
- laboratório atual e máximo
- rendimento do mês
- alertas
Use dados mock inicialmente.
```

---

## Decisões de produto já tomadas

- projeto privado
- uso pessoal
- foco em clareza e disciplina
- o sistema deve sugerir por regra, não por intuição
- o laboratório é opcional e pequeno
- o MVP deve ser feio, mas confiável

---

## Frase guia do projeto

**Não é um bot de lucro. É um sistema para eliminar desperdício financeiro e transformar disciplina em patrimônio.**
