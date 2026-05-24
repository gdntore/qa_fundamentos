 
---

# **1️⃣ O que é Teste de Integração?**

**Definição:**  
O teste de integração verifica **a interação entre diferentes módulos, unidades ou sistemas** para garantir que funcionem corretamente quando combinados.

- Diferente do teste de unidade, que testa partes isoladas, o teste de integração **verifica a colaboração entre partes**.
    

---

# **2️⃣ Objetivo do Teste de Integração**

- Garantir que módulos independentes funcionem bem juntos.
    
- Detectar erros de interface, comunicação, fluxos ou dependência entre módulos.
    
- Reduzir problemas que podem surgir quando o sistema inteiro é combinado.
    

**Exemplo prático:**  
Se temos um app de e-commerce:

- Módulo de cadastro
    
- Módulo de carrinho
    
- Módulo de pagamento
    

O teste de integração verificaria:

- Se após criar uma conta, o usuário consegue adicionar produtos ao carrinho.
    
- Se o carrinho envia corretamente os dados para o módulo de pagamento.
    

---

# **3️⃣ Tipos de Teste de Integração**

1. **Big Bang (Tudo de uma vez)**
    
    - Todos os módulos são integrados e testados juntos.
        
    - Risco: difícil localizar a origem do bug.
        
2. **Incremental**
    
    - Os módulos são integrados **gradualmente**.
        
    - Mais fácil de localizar problemas.
        
    - Pode ser:
        
        - **Top-down:** Começa do módulo principal e integra os secundários.
            
        - **Bottom-up:** Começa dos módulos menores e vai subindo.
            
        - **Sanduíche/misto:** Combinação dos dois.
            

---

# **4️⃣ Ferramentas Comuns**

- **Java:** JUnit + frameworks de integração (Spring Test)
    
- **Python:** `pytest` com fixtures, `unittest` com mocks
    
- **JavaScript:** Jest, Mocha, Cypress (para integração web)
    
- **APIs:** Postman, SoapUI
    

---

# **5️⃣ Benefícios para QA**

- Detecta problemas de comunicação entre módulos antes que cheguem à produção.
    
- Permite testes de fluxo de ponta a ponta em partes críticas do sistema.
    
- Facilita a identificação de dependências quebradas ou mal implementadas.