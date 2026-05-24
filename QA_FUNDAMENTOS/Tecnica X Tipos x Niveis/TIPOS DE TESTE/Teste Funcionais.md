---

# ✅ O que é Teste Funcional?

O **teste funcional** verifica **se o software faz exatamente o que foi especificado nos requisitos funcionais**.

- Foca em **o que o sistema deve fazer**, não em como foi implementado.
- É baseado em **caixa preta**: não é necessário olhar o código.
- Sempre responde: **"O sistema funciona como deveria?"**

---

# 📋 Exemplos de Teste Funcional

- **Login:** Usuário consegue entrar com credenciais válidas.
- **Cadastro:** Sistema salva corretamente os dados de um novo cliente.
- **Carrinho:** Produto adicionado aparece com a quantidade correta.
- **Regra de negócio:** Sistema aplica desconto de 10% para compras acima de R$ 500.

---

# 🔎 Tipos mais comuns de Teste Funcional

- Unitário
- Integração
- Sistema
- Aceitação (UAT, Alfa, Beta)
- Regressão
- Exploratório
- Smoke / Sanidade

---

# 🧪 Características do Teste Funcional

1. **Baseado em requisitos:** Cada funcionalidade deve ter pelo menos um caso de teste.
2. **Focado no usuário:** Simula como o usuário final interage com o sistema.
3. **Caixa preta:** Só importa entrada e saída, não a lógica interna.
4. **Abrange cenários positivos e negativos:**
   - Positivo: usuário faz tudo corretamente → deve funcionar.
   - Negativo: usuário erra (senha incorreta, campo vazio) → sistema deve responder adequadamente.

---

# 🛠️ Ferramentas para Teste Funcional

- **Manuais:** Jira, TestRail, Zephyr.
- **Automatizados:**
  - Web: Selenium, Cypress, Playwright.
  - API: Postman, RestAssured.

---

# 🎯 Dica para entrevistas

> "Teste funcional valida **o que** o sistema faz.
> Teste não funcional valida **como** o sistema se comporta."

Essa distinção é muito cobrada no CTFL e em entrevistas de QA.
