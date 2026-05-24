---

# 🎯 Cenário de Teste vs Caso de Teste

---

# 🔹 Cenário de Teste

- É **mais amplo**, descreve **o que será testado** de forma geral.
- Normalmente escrito em **linguagem natural**, sem tantos detalhes técnicos.
- Serve para **entendimento do time e do cliente**.
- Pode se desdobrar em **vários casos de teste**.

👉 **Exemplos de Cenário de Teste:**
- Verificar o funcionamento do **login de usuários** no sistema.
- Validar o processo de **compra no e-commerce**.

---

# 🔹 Caso de Teste

- É **mais detalhado**, descreve **passo a passo** como o teste deve ser feito.
- Inclui: ID, título, pré-condições, dados de teste, passos, resultado esperado e status.
- Usado principalmente pelo **QA durante a execução dos testes**.
- Um **cenário** pode gerar **diversos casos de teste**.

👉 **Exemplo de Casos de Teste para o Cenário "Login":**

| ID     | Título                        |
| ------ | ----------------------------- |
| CT-001 | Login com credenciais válidas |
| CT-002 | Login com senha inválida      |
| CT-003 | Login com email em branco     |
| CT-004 | Login com conta bloqueada     |

---

# 🧩 Resumo

| Conceito         | Visão | O que descreve             | Quem usa          |
| ---------------- | ----- | -------------------------- | ----------------- |
| Cenário de Teste | Macro | O que será testado         | Time, cliente, PO |
| Caso de Teste    | Micro | Como testar, passo a passo | QA na execução    |

---

# 🎯 Frase para memorizar

> **Cenário de Teste = visão macro (o que será testado).**
> **Caso de Teste = visão micro (como testar, passo a passo).**

---

# 📌 Exemplo completo

**Cenário:** Validar o processo de recuperação de senha.

**Casos de teste gerados:**
- CT-010: Solicitar recuperação com e-mail válido.
- CT-011: Solicitar recuperação com e-mail não cadastrado.
- CT-012: Solicitar recuperação com campo vazio.
- CT-013: Verificar se o link de recuperação expira após 24h.
