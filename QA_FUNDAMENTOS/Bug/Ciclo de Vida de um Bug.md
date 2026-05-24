
---

# 🐞Ciclo de vida de um bug

## 1. Novo (New)

O bug foi encontrado e registrado pelo QA.

Aqui normalmente são adicionados:

- passos para reproduzir,
- evidências,
- severidade,
- prioridade,
- ambiente,
- prints/logs.

👉 Exemplo:  
“Erro ao finalizar pagamento com cartão Visa.”

---

## 2. Atribuído (Assigned)

O bug é atribuído para um desenvolvedor analisar.

👉 O time decide:

- quem vai corrigir,
- quando será tratado.

---

## 3. Aberto / Em andamento (Open / In Progress)

O desenvolvedor começa a investigar e corrigir o problema.

Aqui podem ocorrer:

- análise de causa raiz,
- debug,
- alteração de código.

---

## 4. Corrigido (Fixed / Resolved)

O desenvolvedor implementa a correção.

O bug volta para QA validar.

👉 Importante:  
“Corrigido” não significa necessariamente “funcionando em produção”.

---

## 5. Reteste (Retest)

O QA executa novamente os testes.

Objetivos:

- verificar se o defeito foi corrigido,
- garantir que o fluxo continua funcionando.

---

## 6. Fechado (Closed)

O QA confirma que:

- o problema foi resolvido,
- não existem efeitos colaterais relevantes.

Bug encerrado ✅

---

# 🔁 Possíveis estados alternativos

Nem todo bug segue um fluxo perfeito. Existem estados extras comuns:

---

## Reaberto (Reopened)

O bug continua acontecendo após a correção.

👉 Volta para desenvolvimento.

---

## Rejeitado (Rejected)

O desenvolvedor ou time conclui que:

- não é bug,
- comportamento esperado,
- erro de configuração,
- problema duplicado.

---

## Duplicado (Duplicate)

Já existe outro bug registrado para o mesmo problema.

---

## Adiado (Deferred)

A correção foi postergada para outra versão/release.

👉 Muito comum quando:

- impacto é pequeno,
- existe prazo curto de entrega.

---

## Não reproduzível (Cannot Reproduce)

O desenvolvedor ou QA não consegue reproduzir o problema.

Pode acontecer por:

- ambiente diferente,
- dados inconsistentes,
- bug intermitente.

---

# 🔄 Fluxo resumido

```
Novo  ↓Atribuído  ↓Em andamento  ↓Corrigido  ↓Reteste  ↓Fechado
```

Possíveis desvios:

- Reaberto
- Rejeitado
- Duplicado
- Adiado

---

# 🧠 Exemplo prático

## Cenário

Usuário tenta fazer login e o app fecha.

### Fluxo:

1. QA registra bug → Novo
2. Líder atribui ao dev → Assigned
3. Dev corrige problema → Fixed
4. QA testa novamente → Retest
5. Login funciona → Closed

---

# 📌 Relação com testes de regressão

Após corrigir um bug, normalmente o QA executa:

- **Reteste** → valida correção específica
- **Teste de regressão** → verifica se nada mais quebrou

Essa diferença é muito cobrada em entrevistas e CTFL.

---

# 🎯 Dica para entrevistas

Uma pergunta comum é:

> “O que você faz quando um bug não pode ser reproduzido?”

Boa resposta:

- validar ambiente,
- revisar logs,
- coletar evidências,
- testar dados diferentes,
- conversar com usuário/dev,
- marcar como “Cannot Reproduce” se necessário.