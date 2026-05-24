
---

# **O que é SDLC?**

**SDLC** é o **ciclo de vida de desenvolvimento de software** — uma metodologia que descreve as etapas para criar, testar e entregar software de qualidade.

- Objetivo: Garantir que o software seja **entregue no prazo, funcionando corretamente e com qualidade**.
    
- QA está presente em várias etapas, **não apenas na fase de testes**.


----------------------------------------------------------------------------------------------------------------------------------------------------
# **Fases do SDLC**

As fases podem variar ligeiramente dependendo da metodologia (ágil, cascata, etc.), mas de forma clássica temos:

### **1️⃣ Planejamento e Levantamento de Requisitos (Planning)**

- Definir objetivos do software.
    
- Identificar recursos, prazos e riscos.
    
- QA participa sugerindo padrões de qualidade desde o início.
    

**Exemplo prático:** Decidir que o app deve suportar 1000 usuários simultâneos.

---

### **2️⃣ Análise de Requisitos (Requirements Analysis)**

- Levantar requisitos do sistema: o que ele deve fazer.
    
- Documentar requisitos funcionais e não funcionais.
    
- QA analisa os requisitos para detectar **ambiguidade ou inconsistência**.
    

**Exemplo:** “O botão de pagamento deve funcionar” → QA pergunta: “Que tipos de pagamento? Todos os cartões ou só alguns?”


#### 📌 Resumo: Requisitos Funcionais vs Não Funcionais

|Tipo|Pergunta|Exemplos|Como testar|
|---|---|---|---|
|Funcional|O que o sistema faz?|Cadastro, login, enviar e-mail|Testes funcionais, regressão|
|Não funcional|Como o sistema funciona?|Performance, segurança, usabilidade|Testes de carga, performance, segurança|


---

### **3️⃣ Design / Arquitetura (Design)**

- Definir arquitetura, interface e fluxos do software.
    
- QA revisa o design para identificar possíveis **pontos críticos de falha**.
    

---

### **4️⃣ Implementação / Desenvolvimento (Implementation)**

- Programadores escrevem o código do software.
    
- QA ainda não testa tudo, mas pode começar **testes unitários** ou validar integrações simples.
    

---

### **5️⃣ Testes (Testing)**

- Fase mais conhecida de QA.
    
- Inclui testes funcionais, não funcionais, manuais e automatizados.
    
- QA documenta bugs, valida correções e realiza **testes de regressão**.
    

---

### **6️⃣ Implantação / Deploy (Deployment)**

- Software é liberado para os usuários.
    
- QA pode acompanhar **testes em produção** (smoke tests) para garantir que tudo funcione no ambiente real.
    

---

### **7️⃣ Manutenção (Maintenance)**

- Correção de bugs encontrados após o deploy.
    
- Atualizações e melhorias contínuas.
    
- QA continua validando cada nova versão.