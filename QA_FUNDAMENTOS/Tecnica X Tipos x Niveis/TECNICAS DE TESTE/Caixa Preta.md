
---

# **1️⃣ O que é Teste de Caixa Preta?**

**Definição:**  
O teste de caixa preta é uma técnica em que o **QA não tem acesso ao código-fonte**.

- O foco é **o que o software faz**, e não como ele faz.
    
- O sistema é visto como uma “caixa preta”: você só conhece **entradas e saídas**, mas não vê a lógica interna.
    

📌 Exemplos:

- Testar se um **formulário de login** funciona corretamente.
    
- Verificar se um **carrinho de compras** calcula o valor total certo.
    

---

# **2️⃣ Objetivos do Teste de Caixa Preta**

- Validar se o software atende aos **requisitos funcionais e não funcionais**.
    
- Encontrar erros de interface, comportamento e fluxo de negócio.
    
- Garantir que o sistema funciona conforme o **ponto de vista do usuário**.
    

---

# **3️⃣ Técnicas de Teste de Caixa Preta**

As mais usadas são:

### 🔹 1. **Particionamento de Equivalência (Equivalence Partitioning)**

- Divide os dados de entrada em **grupos equivalentes**.
    
- Se um valor de um grupo funciona, espera-se que os outros do mesmo grupo também funcionem.
    

Exemplo:  
Campo de idade válido: **18 a 60 anos**

- Partições: menor que 18, entre 18 e 60, maior que 60.
    

---

### 🔹 2. **Análise de Valor Limite (Boundary Value Analysis)**

- Testa valores **nas bordas** das partições.
    
- Exemplo: campo de idade (18–60). Testar: 17, **18**, 59, **60**, 61.
    

---

### 🔹 3. **Tabela de Decisão (Decision Table)**

- Usa uma tabela com combinações de entradas e saídas esperadas.
    
- Boa para regras de negócio complexas.
    

---

### 🔹 4. **Teste de Transição de Estados (State Transition Testing)**

- Avalia sistemas que mudam de estado.
    
- Exemplo: um caixa eletrônico → estados: **Cartão inserido → PIN válido → Escolha de operação → Saque → Finalizar**.
    

---

### 🔹 5. **Teste de Caso de Uso (Use Case Testing)**

- Baseado nos **casos de uso do sistema**.
    
- Exemplo: fluxo completo de um pedido em um e-commerce.
    

---

# **4️⃣ Ferramentas Comuns**

- Para testes manuais: **Jira, TestRail, Zephyr** (gerenciamento de casos de teste).
    
- Para testes automatizados de caixa preta: **Selenium, Cypress, Playwright** (interfaces) e **Postman** (APIs).
    

---

# **5️⃣ Vantagens e Desvantagens**

✅ **Vantagens:**

- Foco no ponto de vista do usuário.
    
- Não exige conhecimento do código.
    
- Pode ser feito por testadores independentes da equipe de desenvolvimento.
    

❌ **Desvantagens:**

- Não garante alta cobertura do código (pode deixar caminhos internos sem teste).
    
- Difícil identificar a causa exata de erros (já que não há acesso ao código).
    

---

📌 **Resumo:**

- **Caixa Branca** → olha “dentro” do código (estrutura interna).
    
- **Caixa Preta** → olha “de fora” (entradas e saídas).
    
- **Caixa Cinza** → mistura os dois (acesso parcial ao código).