---

# 🔘 O que é Teste de Caixa Cinza?

O **teste de caixa cinza** é uma combinação das técnicas de caixa preta e caixa branca.

- O QA tem **acesso parcial** ao código ou à estrutura interna do sistema.
- Testa tanto o **comportamento externo** (entradas e saídas) quanto aspectos da **lógica interna**.

👉 O nome vem da mistura: caixa **preta** (sem ver o código) + caixa **branca** (vê o código) = caixa **cinza**.

---

# 🎯 Objetivo

- Encontrar defeitos que nem a caixa preta nem a caixa branca detectariam sozinhas.
- Validar **integração entre camadas** do sistema.
- Testar **segurança, comunicação com banco de dados e APIs internas**.

---

# 📌 Quando usar?

- Testes de **integração entre frontend e backend**.
- Testes de **APIs** onde o QA conhece a estrutura das respostas.
- Testes de **segurança** com acesso parcial à arquitetura.
- Quando o QA tem acesso à documentação técnica mas não ao código-fonte completo.

---

# 🆚 Comparativo das 3 Técnicas

| Técnica       | Acesso ao código | Foco                        | Quem executa               |
| ------------- | ---------------- | --------------------------- | -------------------------- |
| Caixa Preta   | ❌ Nenhum         | Comportamento externo        | QA / Testador              |
| Caixa Branca  | ✅ Total          | Lógica interna e cobertura   | Dev / QA técnico           |
| Caixa Cinza   | ⚪ Parcial        | Integração e fluxo interno   | QA com conhecimento técnico |

---

# 🧪 Exemplo prático

Num sistema de e-commerce:

- **Caixa Preta:** QA testa o checkout sem ver o código.
- **Caixa Branca:** Dev valida o cálculo de desconto dentro do código.
- **Caixa Cinza:** QA conhece a estrutura da API de pagamento e valida se os dados enviados pelo frontend chegam correctamente ao backend.

---

# 🎓 Dica para entrevistas

Pergunta comum:

> "Qual a diferença entre caixa preta, branca e cinza?"

Boa resposta:

- Caixa preta → testa **o quê** o sistema faz, sem ver o código.
- Caixa branca → testa **como** o código funciona internamente.
- Caixa cinza → combina os dois, com acesso parcial à estrutura interna.
