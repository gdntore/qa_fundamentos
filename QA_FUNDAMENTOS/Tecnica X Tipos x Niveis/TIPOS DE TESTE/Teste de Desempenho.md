
---

# **1️⃣ O que é Teste de Desempenho?**

**Definição:**  
O teste de desempenho avalia **como o sistema se comporta sob determinadas condições**, verificando sua **velocidade, estabilidade, escalabilidade e capacidade de resposta**.

- Ele não testa _se o sistema funciona_, mas _como ele funciona_ em termos de **eficiência**.
    
- Focado em **qualidade não funcional**.
    

📌 Exemplo prático:

- Um site deve carregar a página inicial em até **2 segundos**.
    
- Um sistema de pagamentos deve processar **500 transações por minuto** sem falhar.
    

---

# **2️⃣ Objetivo do Teste de Desempenho**

- Identificar gargalos de performance (lentos ou ineficientes).
    
- Garantir que o software suporte a **quantidade esperada de usuários**.
    
- Medir **tempo de resposta**, **taxa de transferência**, **uso de recursos** (CPU, memória, rede).
    
- Preparar o sistema para **uso real em produção**.
    

---

# **3️⃣ Tipos de Teste de Desempenho**

1. **Teste de Carga (Load Testing)**
    
    - Mede o comportamento do sistema sob **carga normal ou esperada**.
        
    - Exemplo: verificar se um site suporta **1000 usuários simultâneos**.
        
2. **Teste de Stress (Stress Testing)**
    
    - Avalia o sistema sob **carga extrema**, além do esperado.
        
    - Exemplo: quantos usuários simultâneos um site suporta antes de travar?
        
3. **Teste de Volume (Volume Testing)**
    
    - Verifica como o sistema lida com **grandes volumes de dados**.
        
    - Exemplo: importar **1 milhão de registros** em um banco de dados.
        
4. **Teste de Estabilidade/Soak (Endurance Testing)**
    
    - Mede o desempenho do sistema por **longos períodos de tempo**.
        
    - Exemplo: manter o sistema rodando por **72h seguidas** e verificar consumo de memória.
        

---

# **4️⃣ Ferramentas Comuns**

- **JMeter (Apache)** – muito usado para testes de carga e stress.
    
- **LoadRunner (Micro Focus)** – robusto, usado em grandes empresas.
    
- **Gatling** – ferramenta moderna para performance em APIs.
    
- **Locust** – baseado em Python, usado para simulações de carga.
    

---

# **5️⃣ Benefícios do Teste de Desempenho**

✅ Identifica gargalos de sistema antes que chegue ao usuário.  
✅ Garante **boa experiência de uso** (tempo de resposta rápido).  
✅ Evita falhas em **picos de acessos** (como promoções online).  
✅ Dá segurança para escalar o sistema.

❌ Desvantagens:

- Pode ser **custoso** (infraestrutura simulada de carga).
    
- Exige **ferramentas e conhecimento técnico** especializado.
    

---

📌 **Resumo:**  
O **teste de desempenho** garante que o sistema **responda de forma rápida, estável e eficiente**, mesmo sob condições de carga e uso intensivo.