
---

# **1️⃣ O que é Teste de Segurança?**

**Definição:**  
O teste de segurança avalia se o software é **resistente a ataques** e se **protege dados e recursos contra acessos não autorizados**.

- O foco é garantir **confidencialidade, integridade e disponibilidade (CIA)** da informação.
    
- Identifica vulnerabilidades que poderiam ser exploradas por hackers.
    

📌 Exemplo prático:

- Testar se um usuário sem permissão consegue acessar páginas restritas.
    
- Tentar injetar código malicioso (SQL Injection) em campos de formulário.
    

---

# **2️⃣ Objetivo do Teste de Segurança**

- Detectar **vulnerabilidades** antes que sejam exploradas.
    
- Validar mecanismos de **autenticação e autorização**.
    
- Garantir **proteção de dados sensíveis** (senhas, cartões de crédito).
    
- Avaliar a **resposta do sistema a ataques** (resiliência).
    

---

# **3️⃣ Tipos de Teste de Segurança**

1. **Teste de Penetração (Pentest):**
    
    - Simula ataques reais para explorar vulnerabilidades.
        
    - Pode ser feito com abordagem **caixa preta, branca ou cinza**.
        
2. **Teste de Vulnerabilidade:**
    
    - Usa ferramentas automáticas para encontrar falhas conhecidas.
        
    - Exemplo: scanner de vulnerabilidades.
        
3. **Teste de Autenticação e Autorização:**
    
    - Verifica se apenas usuários válidos têm acesso ao sistema e às permissões corretas.
        
4. **Teste de Criptografia:**
    
    - Avalia se dados confidenciais estão sendo armazenados e transmitidos de forma segura.
        
5. **Teste de Segurança em APIs:**
    
    - Verifica se endpoints estão protegidos contra ataques (ex: brute force, injection).
        

---

# **4️⃣ Ferramentas Comuns**

- **OWASP ZAP** → ferramenta gratuita para testes de segurança em aplicações web.
    
- **Burp Suite** → muito usada em pentests de aplicações web.
    
- **Nessus** → scanner de vulnerabilidades.
    
- **Metasploit** → plataforma de testes de penetração.
    

---

# **5️⃣ Benefícios do Teste de Segurança**

✅ Previne ataques e vazamentos de dados.  
✅ Garante conformidade com normas e leis (LGPD, GDPR, PCI-DSS).  
✅ Protege a imagem e reputação da empresa.  
✅ Reduz riscos financeiros e legais.

❌ Desafios:

- Requer **especialistas qualificados** (pentesters, analistas de segurança).
    
- Pode ser **caro e demorado** dependendo da profundidade.
    
- Ameaças evoluem constantemente → precisa ser feito de forma contínua.
    

---

# **6️⃣ Relação com QA**

Enquanto o QA funcional garante que “o sistema funciona como esperado”, o **teste de segurança garante que o sistema não faz o que **não deveria fazer** — como permitir invasões ou vazamento de dados.

---

📌 **Resumo:**  
O **teste de segurança** identifica e corrige vulnerabilidades que poderiam comprometer o sistema, protegendo dados, usuários e a própria empresa contra riscos cibernéticos.