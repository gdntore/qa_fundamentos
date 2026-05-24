
---

# 🌐 O que são HTTP Status Codes?

São **códigos de resposta** que a API retorna para indicar **o resultado da requisição**.

📌 Eles dizem:

- Se deu certo
    
- Se o erro foi do **cliente (QA / frontend)**
    
- Ou do **servidor (backend)**
    

---

# 🔢 Classes de Status Code

| Classe     | Intervalo | Significado      |
| ---------- | --------- | ---------------- |
| 🟢 **1xx** | 100–199   | Informativo      |
| 🟢 **2xx** | 200–299   | Sucesso          |
| 🟡 **3xx** | 300–399   | Redirecionamento |
| 🔴 **4xx** | 400–499   | Erro do cliente  |
| 🔴 **5xx** | 500–599   | Erro do servidor |

👉 **QA foca principalmente em 2xx, 4xx e 5xx**

---

# ✅ Status Codes de Sucesso (2xx)

### **200 OK**

✔️ Requisição bem-sucedida  
📌 Usado em:

- GET
    
- PUT
    
- PATCH
    

`GET /users/1 → 200 OK`

---

### **201 Created**

✔️ Recurso criado com sucesso  
📌 Usado em:

- POST
    

`POST /users → 201 Created`

👉 **Boa prática**: retornar o recurso criado

---

### **204 No Content**

✔️ Sucesso sem retorno de body  
📌 Usado em:

- DELETE
    
- PUT (em alguns casos)
    

`DELETE /users/1 → 204 No Content`

👉 QA valida que **não vem body**

---

# 🔁 Redirecionamento (3xx)

Menos comum em APIs REST puras, mas pode aparecer.

### **301 / 302**

- Redirecionamento permanente / temporário
    

📌 QA verifica:

- Header `Location`
    
- Se o redirecionamento é esperado
    

---

# ❌ Erros do Cliente (4xx)

👉 **Erro na requisição enviada**

---

### **400 Bad Request**

❌ Requisição inválida  
📌 Exemplos:

- JSON malformado
    
- Campo obrigatório faltando
    
- Tipo errado (string em vez de number)
    

`POST /users → 400 Bad Request`

---

### **401 Unauthorized**

❌ Falta autenticação  
📌 Exemplo:

- Token ausente
    
- Token inválido
    

`GET /users → 401 Unauthorized`

---

### **403 Forbidden**

❌ Autenticado, mas sem permissão  
📌 Exemplo:

- Usuário comum acessando recurso admin
    

`DELETE /admin/users → 403 Forbidden`

---

### **404 Not Found**

❌ Recurso não existe  
📌 Exemplo:

- ID inexistente
    
- Endpoint errado
    

`GET /users/999 → 404 Not Found`

---

### **409 Conflict**

❌ Conflito de dados  
📌 Exemplo:

- Email duplicado
    
- CPF já cadastrado
    

`POST /users → 409 Conflict`

---

### **422 Unprocessable Entity**

❌ Dados corretos, mas inválidos semanticamente  
📌 Exemplo:

- Email em formato errado
    
- Password fraca
    

`POST /users → 422 Unprocessable Entity`

👉 Muito usado em APIs modernas

---

# 💥 Erros do Servidor (5xx)

👉 **Erro no backend**, não na requisição

---

### **500 Internal Server Error**

💥 Erro genérico do servidor  
📌 Pode indicar:

- Bug
    
- Exception não tratada
    

`GET /users → 500`

👉 QA **reporta bug imediatamente**

---

### **502 Bad Gateway**

💥 Problema entre servidores  
📌 Exemplo:

- API depende de outro serviço fora do ar
    

---

### **503 Service Unavailable**

💥 Serviço indisponível  
📌 Exemplo:

- Manutenção
    
- Sobrecarga
    

---

### **504 Gateway Timeout**

💥 Servidor demorou demais  
📌 Exemplo:

- Query lenta
    
- Timeout de integração
    

---

# 🧪 Como QA testa Status Codes?

### ✔️ Testes positivos

- Dados válidos → **2xx**
    
- CRUD completo
    

### ❌ Testes negativos

- Campos faltando → **400**
    
- Token inválido → **401**
    
- Sem permissão → **403**
    
- ID inexistente → **404**
    

### 🔥 Testes de erro

- Forçar falha → **5xx**
    
- Verificar mensagem de erro
    
- Confirmar que **não expõe dados sensíveis**
    

---

# 📌 Tabela-resumo para entrevistas

| Status | Quando usar       |
| ------ | ----------------- |
| 200    | Sucesso geral     |
| 201    | Recurso criado    |
| 204    | Sucesso sem body  |
| 400    | Request inválido  |
| 401    | Não autenticado   |
| 403    | Sem permissão     |
| 404    | Não encontrado    |
| 409    | Conflito          |
| 422    | Erro de validação |
| 500    | Erro no servidor  |