
---

# 🐞 Estrutura de um Bug Report

## 1. Título (Summary / Title)

Deve resumir o problema de forma curta e clara.

### ✅ Bom exemplo

> “Erro 500 ao finalizar pagamento com cartão Visa”

### ❌ Ruim

> “Sistema quebrado”

---

# 2. Ambiente (Environment)

Informações do ambiente onde o problema ocorreu.

Exemplos:

- aplicação/web/mobile,
- versão do sistema,
- navegador,
- dispositivo,
- sistema operacional.

### Exemplo

- Ambiente: Homologação
- Chrome 125
- Android 14
- App v2.3.1

---

# 3. Pré-condições (Preconditions)

O que precisa existir antes do teste.

### Exemplo

- Usuário autenticado
- Produto adicionado ao carrinho

---

# 4. Passos para reproduzir (Steps to Reproduce)

Sequência exata para reproduzir o bug.

👉 Devem ser numerados e objetivos.

### Exemplo

1. Acessar carrinho
2. Clicar em “Finalizar compra”
3. Selecionar cartão Visa
4. Confirmar pagamento

---

# 5. Resultado esperado (Expected Result)

O comportamento correto do sistema.

### Exemplo

> “Pagamento deve ser processado com sucesso.”

---

# 6. Resultado atual (Actual Result)

O que realmente aconteceu.

### Exemplo

> “Sistema retorna erro 500 e encerra a operação.”

---

# 7. Severidade e Prioridade

Classificação do impacto e urgência.

Exemplo:

- Severidade: Alta
- Prioridade: Crítica

---

# 8. Evidências (Attachments)

Adicionar provas ajuda muito:

- screenshots,
- vídeos,
- logs,
- payloads,
- prints de console/network.

---

# 📌 Exemplo completo

## Título

Erro 500 ao finalizar compra com cartão Visa

## Ambiente

- Homologação
- Chrome 125
- Windows 11

## Pré-condição

Usuário logado com produto no carrinho

## Passos

1. Abrir checkout
2. Selecionar Visa
3. Inserir dados válidos
4. Confirmar pagamento

## Resultado esperado

Compra finalizada com sucesso

## Resultado atual

API retorna erro 500

## Severidade

Alta

## Prioridade

Alta

## Evidência

Print anexado + log da requisição

---

# 🧠 Boas práticas

## ✅ Seja objetivo

Evite textos longos e confusos.

---

## ✅ Seja reproduzível

Se o dev não consegue reproduzir, o bug pode ficar parado.

---

## ✅ Não misture múltiplos bugs

Cada problema deve ter um ticket separado.

---

## ✅ Use títulos claros

Facilita busca e rastreabilidade.

---

## ✅ Informe frequência

- Sempre acontece?
- Intermitente?
- Apenas em produção?

---

# 🚫 Erros comuns de QA iniciante

|Erro|Problema|
|---|---|
|“Não funciona”|Muito genérico|
|Sem passos claros|Dev não reproduz|
|Sem evidência|Dificulta análise|
|Misturar vários problemas|Confunde correção|
|Prioridade errada|Impacta planejamento|

---

# 🛠️ Ferramentas comuns para reportar bugs

- Jira
- Azure DevOps
- Bugzilla
- Trello
- Redmine

---

# 🎯 Dica importante para entrevistas

Muitos recrutadores observam:

- clareza,
- comunicação,
- organização,
- pensamento crítico.

Um QA que reporta bem economiza horas do time inteiro.