---

---

---

# 1️⃣ O que é Teste de Unidade?

**Definição:**  
O teste de unidade verifica **a menor parte testável de um software**, geralmente **uma função, método ou classe**, para garantir que funciona corretamente de forma isolada.

- O foco é **uma unidade de código por vez**.
    
- Geralmente é feito pelos próprios desenvolvedores.

--------------------------------------------------------------------------

# 2️⃣ Objetivo do Teste de Unidade

- Garantir que cada parte do código faça exatamente o que deveria fazer.
    
- Detectar erros **bem cedo** no desenvolvimento.
    
- Facilitar manutenção e refatoração do código.

**Exemplo prático:**  
Se você tem uma função que soma dois números:

ex 1:
def soma(a, b):
    return a + b

ex 2:
assert soma(2, 3) == 5
assert soma(-1, 1) == 0

Se a função não retornar os valores corretos, o teste falha.

---

# **3️⃣ Características do Teste de Unidade**

1. **Isolado:** Testa apenas uma unidade de código, sem depender de outros módulos.
    
2. **Automatizável:** Normalmente executado por frameworks de teste.
    
3. **Rápido:** Como testa pequenas partes do código, é executado rapidamente.
    
4. **Repetível:** Pode ser executado sempre que houver mudanças no código.
    

---

# **4️⃣ Ferramentas Comuns para Teste de Unidade**

- **Python:** `unittest`, `pytest`
    
- **Java:** `JUnit`
    
- **JavaScript:** `Jest`, `Mocha`
    
- **C#:** `NUnit`
    

---

# **5️⃣ Benefícios para QA**

- Detecta bugs cedo, reduzindo custos de correção.
    
- Facilita testes de integração e sistemas maiores.
    
- Fornece documentação do comportamento esperado de funções/métodos.