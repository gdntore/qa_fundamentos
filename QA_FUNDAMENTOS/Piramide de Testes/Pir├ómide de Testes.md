
---

# 🔺 O que é a Pirâmide de Testes?

A ideia principal é:

> Quanto mais baixo na pirâmide, mais testes devemos ter.

Porque testes da base são:

- mais rápidos,
- baratos,
- estáveis,
- fáceis de manter.

---

# 🧱 Estrutura da Pirâmide

```
        UI / E2E  
     ----------------  
        Integração  
 --------------------------  
        Unitários
```

---

# 1. Testes Unitários (Base da pirâmide)

São os testes mais numerosos.

Validam pequenas partes do código:

- funções,
- métodos,
- classes,
- componentes isolados.

👉 Executados normalmente pelos desenvolvedores.

---

## Características

|Característica|Descrição|
|---|---|
|Muito rápidos|Milissegundos|
|Baixo custo|Fácil manutenção|
|Isolados|Sem banco/API real|
|Alta cobertura|Grande quantidade|

---

## Exemplo

Função:

```
soma(2,2)
```

Resultado esperado:

```
4
```

---

## Ferramentas comuns

- JUnit
- Jest
- pytest

---

# 2. Testes de Integração (Meio da pirâmide)

Validam comunicação entre componentes.

Exemplos:

- API + banco
- frontend + backend
- microserviços

---

## Objetivo

Garantir que módulos funcionem juntos corretamente.

---

## Exemplo

Testar:

- endpoint cria usuário
- usuário realmente salvo no banco

---

## Características

|Característica|Descrição|
|---|---|
|Mais lentos|Dependem de integração|
|Mais complexos|Ambiente mais real|
|Quantidade média|Menos que unitários|

---

# 3. Testes End-to-End / UI (Topo da pirâmide)

Simulam comportamento real do usuário.

👉 Testam o sistema completo.

---

## Exemplo

Fluxo completo:

1. Login
2. Escolher produto
3. Finalizar compra
4. Confirmar pagamento

---

## Características

|Característica|Descrição|
|---|---|
|Mais lentos|Navegador/interface|
|Mais caros|Alta manutenção|
|Mais frágeis|Quebram facilmente|
|Menor quantidade|Apenas fluxos críticos|

---

## Ferramentas comuns

- Selenium
- Cypress
- Playwright

---

# 🎯 Ideia principal da pirâmide

## ✅ Muitos testes unitários

Porque são:

- rápidos,
- baratos,
- confiáveis.

---

## ⚠️ Poucos testes E2E

Porque:

- são lentos,
- frágeis,
- caros para manter.

---

# 📌 Distribuição típica

Não existe regra fixa, mas normalmente:

|Tipo|Quantidade|
|---|---|
|Unitários|70%|
|Integração|20%|
|E2E/UI|10%|

---

# 🚫 Problema: Pirâmide invertida

Quando há:

- poucos testes unitários,
- muitos testes UI/E2E.

Isso gera:

- execução lenta,
- pipelines demorados,
- manutenção difícil,
- testes instáveis.

---

# 🧠 Exemplo visual da pirâmide invertida

```
      MUITOS E2E ❌   ------------------      poucos integração   ------------------      poucos unitários
```

👉 Muito comum em times iniciantes em automação.

---

# 🔄 Relação com CI/CD

A pirâmide ajuda pipelines serem:

- rápidos,
- confiáveis,
- escaláveis.

Fluxo comum:

```
Commit → Unitários → Integração → E2E
```

---

# 🧪 Exemplo real num e-commerce

## Unitário

Calcular desconto corretamente.

---

## Integração

API de pagamento salva pedido no banco.

---

## E2E

Usuário compra produto do início ao fim.

---

# 📚 Conceitos relacionados

## Smoke Tests

Frequentemente ficam no topo:

- poucos,
- rápidos,
- críticos.

---

## Testes de API

Normalmente ficam:

- entre unitário e integração.

---

## Contract Testing

Muito usado em microserviços.

Ferramenta famosa:

- Pact

---

# 🎓 Dica para entrevistas

Pergunta comum:

> “Por que não automatizar tudo em UI?”

Boa resposta:

- UI é lenta,
- frágil,
- cara de manter,
- testes unitários detectam problemas mais cedo.

---

# 🧠 Resumo rápido

|Camada|Objetivo|Quantidade|
|---|---|---|
|Unitário|Testar código isolado|Muitos|
|Integração|Validar comunicação|Médio|
|E2E/UI|Simular usuário real|Poucos|

---

# 🎯 Frase clássica para memorizar

> “Quanto mais alto na pirâmide, mais caro e lento é o teste.”