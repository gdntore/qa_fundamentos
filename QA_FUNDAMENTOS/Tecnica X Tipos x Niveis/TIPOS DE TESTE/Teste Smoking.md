
---

# Origem do nome

O termo vem da engenharia de hardware.

👉 Quando um equipamento era ligado:

- se saísse fumaça, havia falha grave 😅
- se não saísse fumaça, pelo menos o básico funcionava

Em software, significa:

- validar rapidamente as funções críticas.

---

# ✅ Objetivos do Smoke Test

Verificar se:

- sistema inicia corretamente,
- funcionalidades principais funcionam,
- ambiente está estável,
- build pode seguir para testes completos.

---

# 📌 Exemplos de Smoke Test

Num e-commerce:

- Login funciona
- Produto abre
- Carrinho adiciona item
- Checkout abre

👉 Não testa profundamente.  
👉 Apenas valida o fluxo principal.

---

# 🧩 Características do Smoke Test

|Característica|Descrição|
|---|---|
|Superficial|Testa o básico|
|Rápido|Poucos minutos|
|Crítico|Valida funções principais|
|Inicial|Executado logo após deploy/build|
|Pode ser automatizado|Muito comum em CI/CD|

---

# 🔄 Quando executar?

Normalmente após:

- novo deploy,
- nova build,
- correção importante,
- atualização do ambiente,
- integração de código.

---

# 🆚 Smoke Test vs Sanity Test

Essa diferença cai MUITO em entrevistas.

|Smoke Test|Sanity Test|
|---|---|
|Verifica estabilidade geral|Verifica correção específica|
|Amplo e superficial|Mais focado|
|Executado após nova build|Executado após bug fix|
|Objetivo: aceitar/rejeitar build|Objetivo: validar mudança|

---

# 🎯 Exemplo prático

## Smoke Test

Após deploy:

- login abre?
- API responde?
- tela principal carrega?

👉 Se falhar → build rejeitada.

---

## Sanity Test

Bug corrigido no checkout:

- QA valida apenas fluxo relacionado ao pagamento.

👉 Foco específico.

---

# 🤖 Smoke Test na automação

Muito usado em pipelines CI/CD com ferramentas como:

- Jenkins
- GitHub Actions
- GitLab

Fluxo comum:

```
Deploy → Smoke Test → Testes completos
```

Se Smoke falhar:

- pipeline para automaticamente.

---

# 🧠 Exemplo simples de casos de Smoke Test

|Funcionalidade|Resultado esperado|
|---|---|
|Login|Usuário acessa sistema|
|Dashboard|Página carrega|
|API principal|Status 200|
|Banco|Conexão ativa|

---

# 🚫 O que NÃO é Smoke Test

- Teste detalhado
- Teste exploratório profundo
- Teste completo de regressão
- Validação de regras complexas

---

# 🎓 Dica para CTFL e entrevistas

Forma fácil de memorizar:

> Smoke Test = “o sistema pelo menos funciona?”

Ou:

> “Teste rápido para decidir se vale continuar testando.”