# PRD & SDD: [Feature Name]

<!--
  Este template é lido pelo Pi Agent e seu Orquestrador.
  Campos (*) são obrigatórios. Campos (🤖) influenciam comportamento do agente.
  Campos (🧪) são usados diretamente pelo Builder para escrever os testes.
-->

---

## 1. Metadados do Pitch (*)

```yaml
pitch_id:    pitch-{nome-kebab-case}
cycle:       cycle-1
status:      SHAPING         # SHAPING | BETTING | BUILDING | VALIDATING | DONE
mode:        HIBRIDO         # DOWN_HILL | HIBRIDO | UP_HILL
created_at:  YYYY-MM-DD
updated_at:  YYYY-MM-DD
author:      {seu nome}
```

---

## 2. Problem & Appetite (*)

**Problem Statement**:
[Descreva o problema sob a perspectiva do usuário e do negócio.]

**Appetite — Tempo** (*): [Ex: 3 dias]

**Appetite — Token Budget** (*) (🤖):
```yaml
budget_usd:     20.00
alert_at_pct:   90
```

---

## 3. Solução & Arquitetura (*)

**Technical Approach**: [Abordagem técnica em nível suficiente para delimitar fronteiras.]

### 3.1 Stack Aprovada (🤖)
```yaml
stack:
  - react
  - nodejs
  - postgresql
  - typescript
  - prisma
  - vitest        # runner de testes — obrigatório declarar
```

### 3.2 Arquivos que NÃO podem ser tocados (🤖)
```
auth/**
config/secrets.*
prisma/migrations/**
```

---

## 4. Scopes & Hill Chart (*) (🤖)

```yaml
scopes:
  - id:          {scope-id}
    name:        "{nome legível}"
    hill:        0
    status:      Up Hill
    tags:        [backend, api, rest]
    description: >
      [O que este scope entrega]
    # skill_override: backend-node
```

| Scope ID | Nome | Hill | Tags | Override |
|----------|------|------|------|---------|
| {scope-1} | {nome} | 0 | backend, api | — |
| {scope-2} | {nome} | 65 | frontend, ui | — |

---

## 5. BDD Acceptance Criteria (*) (🧪)

<!--
  IMPORTANTE: Estes cenários serão traduzidos DIRETAMENTE em código de teste pelo Builder.
  O Validator vai conferir que cada cenário tem um teste correspondente no manifesto.

  Regras para escrever bons critérios:
  - Given: estado inicial do sistema — deve ser reproduzível em teste
  - When:  ação única e precisa — deve ser chamável em código
  - Then:  resultado verificável automaticamente — sem ambiguidade
  - Evite "funciona corretamente", "responde adequadamente" — seja preciso
-->

**Feature**: [Nome da feature]

### Cenário 1: [Nome — happy path] 🧪
```gherkin
Given [estado inicial reproduzível em teste]
When  [ação precisa e chamável em código]
Then  [resultado verificável — status HTTP, valor retornado, estado do banco...]
```

### Cenário 2: [Nome — erro esperado] 🧪
```gherkin
Given [estado inicial]
When  [ação que deve falhar]
Then  [erro específico esperado — código, mensagem, comportamento]
```

### Cenário 3: [Nome — edge case] 🧪
```gherkin
Given [condição de borda]
When  [ação]
Then  [comportamento esperado na borda]
```

<!--
  Mínimo recomendado: 1 happy path + 1 erro + 1 edge case por scope.
  O Builder escreverá exatamente um teste por cenário declarado aqui.
  Cenários vagos serão sinalizados pelo Builder antes de escrever o teste.
-->

---

## 6. Rabbit Holes & No-Gos (*) (🤖)

### 6.1 Rabbit Holes — Atenção
- [ ] [Ex: não otimizar queries nesta etapa]
- [ ] [Ex: não generalizar — apenas o caso necessário agora]

### 6.2 No-Gos — PROIBIDO
- `DO NOT` [Ex: alterar `auth/`]
- `DO NOT` [Ex: introduzir libs fora da stack aprovada]
- `DO NOT` [Ex: modificar schema sem migration aprovada]

---

## 7. Handoff entre Scopes (🤖)

### 7.1 Grafo de Dependências
```
{scope-backend} ──→ {scope-frontend}
{scope-A} e {scope-B}   (paralelos)
```

### 7.2 Contratos de Interface
**{scope-backend} produz:**
```typescript
// src/types/{scope-id}.contract.ts
export interface {Entidade}Response { ... }
export interface {Entidade}Request  { ... }
export const ENDPOINTS = { ... } as const
```

---

## 8. Skills de Validação (🤖)

```yaml
validation_skills:
  required:           # sempre executar
    - qa-unit         # executa testes unitários e de integração do Builder
    - qa-bdd          # executa testes BDD do Builder + verifica rastreabilidade
    - lint-general    # análise estática
  optional:           # executar se score >= 50
    - security-scan
  skip:               # nunca executar neste pitch
    - perf-check
```

---

## 9. Definição de Pronto

- [ ] Todos os scopes com `status: Done` e `hill: 100`
- [ ] `tests/manifest-{scope-id}.json` entregue pelo Builder para cada scope
- [ ] Cobertura BDD 100% — cada cenário desta seção 5 tem um teste no manifesto
- [ ] Todos os testes passando: unitários, integração e BDD
- [ ] Skills de validação sem erros críticos
- [ ] `validation-report-{pitch_id}.md` com veredito `APPROVED`
- [ ] `state.json` atualizado com `status: DONE`

---

## 10. Notas & Decisões

| Data | Decisão | Razão |
|------|---------|-------|
| YYYY-MM-DD | [decisão] | [razão] |
