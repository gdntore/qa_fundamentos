
---

# **1️⃣ O que é Teste de Caixa Branca?**

**Definição:**  
É uma técnica de teste em que o **QA (ou desenvolvedor)** tem acesso ao **código-fonte** e à lógica interna do sistema.

- O objetivo é verificar se o **fluxo interno do código funciona como esperado**.
    
- Também é conhecido como **teste estrutural** ou **teste de vidro**.
    

📌 Diferente do **teste de caixa preta** (focado no comportamento do software sem olhar o código), no caixa branca nós avaliamos a **estrutura interna**.

---

# **2️⃣ Objetivos do Teste de Caixa Branca**

- Verificar se o código segue o fluxo lógico correto.
    
- Validar estruturas de decisão (if, else, loops, etc.).
    
- Garantir que **todos os caminhos possíveis do código** sejam testados.
    
- Aumentar a **cobertura de código** (code coverage).
    

---

# **3️⃣ Principais Técnicas de Caixa Branca**

### 🔹 1. **Cobertura de Instruções (Statement Coverage)**

- Verifica se **todas as instruções** do código são executadas ao menos uma vez.
    
- Exemplo: cada linha de um método precisa ser testada.
    

`if x > 0:     print("Positivo") print("Fim")`

👉 O teste deve garantir que o `if` seja executado e também o `print("Fim")`.

---

### 🔹 2. **Cobertura de Decisões (Decision Coverage / Branch Coverage)**

- Verifica se **todas as condições lógicas** (true/false) foram avaliadas.
    
- Exemplo:
    

`if idade >= 18:     print("Maior de idade") else:     print("Menor de idade")`

👉 É necessário criar dois testes: um com idade ≥ 18 e outro com idade < 18.

---

### 🔹 3. **Cobertura de Caminhos (Path Coverage)**

- Verifica **todos os caminhos possíveis** dentro do código.
    
- Mais abrangente que os anteriores.
    
- Exemplo: em um código com dois `if`, existem 4 combinações possíveis (V/F).
    

---

### 🔹 4. **Cobertura de Condições (Condition Coverage)**

- Cada condição booleana dentro de uma decisão deve ser testada em **true** e **false**.
    

Exemplo:

`if (a > 0) and (b > 0):     print("Ambos positivos")`

👉 São necessários testes para cobrir:

- `a > 0` verdadeiro e falso
    
- `b > 0` verdadeiro e falso
    

---

### 🔹 5. **Teste de Fluxo de Dados (Data Flow Testing)**

- Foca em como as variáveis são **criadas, usadas e destruídas** no programa.
    
- Ajuda a encontrar variáveis não inicializadas, ou nunca usadas.
    

---

### 🔹 6. **Loop Testing (Teste de Laços/Repetições)**

- Testa estruturas de repetição (`for`, `while`).
    
- Inclui:
    
    - Zero iterações
        
    - Uma iteração
        
    - Muitas iterações (caso de estresse)
        

---

# **4️⃣ Ferramentas de Apoio**

- **Cobertura de código:** SonarQube, JaCoCo (Java), Coverage.py (Python), Istanbul (JavaScript).
    
- **Testes automatizados:** JUnit, PyTest, NUnit.
    

---

# **5️⃣ Vantagens e Desvantagens**

✅ **Vantagens:**

- Detecta erros lógicos e estruturais.
    
- Garante alta cobertura de código.
    
- Identifica caminhos de execução não utilizados.
    

❌ **Desvantagens:**

- Exige conhecimento de programação.
    
- Pode ser caro e demorado em sistemas grandes.
    
- Não garante que o sistema atenda ao que o usuário espera (necessário combinar com **caixa preta**).
    

---

👉 Resumindo: o **teste de caixa branca** é mais **técnico e voltado para a lógica interna**, enquanto o de **caixa preta** é mais voltado para a **funcionalidade do ponto de vista do usuário**