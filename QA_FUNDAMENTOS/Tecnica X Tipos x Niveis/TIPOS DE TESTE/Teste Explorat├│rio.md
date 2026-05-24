
---

# 🔍 O que é Teste Exploratório?

É uma abordagem baseada em:

- investigação,
- criatividade,
- experiência do testador,
- descoberta de comportamentos inesperados.

👉 O QA vai “explorando” o sistema enquanto pensa em cenários e riscos.

---

# 🎯 Objetivo principal

Encontrar defeitos que:

- testes roteirizados talvez não encontrem,
- acontecem em cenários incomuns,
- surgem por comportamento inesperado do usuário.

---

# 🧠 Como funciona?

Durante o teste o QA:

1. Aprende sobre o sistema
2. Cria hipóteses
3. Executa testes
4. Observa resultados
5. Adapta próximos passos

Tudo em tempo real.

---

# 📌 Exemplo prático

Imagine um app bancário.

Um caso de teste comum verifica:

- login válido,
- transferência normal.

No teste exploratório o QA pode tentar:

- colar emojis no campo de valor 💸
- clicar múltiplas vezes rapidamente
- alternar internet durante pagamento
- usar caracteres especiais
- abrir múltiplas abas

👉 Muitos bugs reais aparecem assim.

---

# 🧩 Características do Teste Exploratório

|Característica|Descrição|
|---|---|
|Pouco roteirizado|Não depende de scripts rígidos|
|Criativo|Baseado em experiência|
|Adaptável|Muda conforme descobertas|
|Investigativo|Busca comportamento inesperado|
|Dinâmico|Aprender e testar ao mesmo tempo|

---

# ✅ Vantagens

## Descobre bugs difíceis

Principalmente:

- usabilidade,
- comportamento estranho,
- fluxos não previstos.

---

## Mais próximo do comportamento real do usuário

Usuários reais não seguem roteiro 😅

---

## Rápido para começar

Não exige documentação extensa.

---

## Excelente para sistemas novos

Quando ainda não existem muitos casos de teste.

---

# 🚫 Desvantagens

|Problema|Explicação|
|---|---|
|Difícil reproduzir|Se não documentar bem|
|Cobertura menos mensurável|Nem sempre há rastreabilidade|
|Depende da experiência do QA|QAs iniciantes podem explorar pouco|
|Pode virar teste aleatório|Sem foco ou objetivo|

---

# 🆚 Exploratório vs Teste Scriptado

|Exploratório|Scriptado|
|---|---|
|Flexível|Segue roteiro|
|Criativo|Padronizado|
|Adaptável|Repetível|
|Descobre comportamentos inesperados|Valida requisitos específicos|

---

# 🧪 Técnicas comuns no Exploratório

## Session-Based Testing

Teste exploratório com:

- tempo definido,
- objetivo específico,
- anotações.

Exemplo:

> “Explorar falhas no checkout durante 30 minutos.”

---

## Error Guessing

Baseado na experiência do QA.

👉 “Acho que isso pode quebrar aqui.”

Muito citado no CTFL.

---

# 📌 Quando usar?

Muito útil em:

- aplicações novas,
- pouco documentadas,
- testes de usabilidade,
- validação rápida,
- sistemas complexos,
- antes do release.

---

# 🤖 Exploratório e automação

Teste exploratório normalmente é:

- mais manual,
- baseado em raciocínio humano.

Automação ajuda depois:

- repetindo cenários encontrados.

---

# 🎯 Exemplo real de cenário exploratório

## Sistema de cadastro

QA tenta:

- nome com 300 caracteres
- copiar/colar SQL
- trocar idioma do navegador
- atualizar página durante envio
- abrir 10 abas simultaneamente

👉 Isso frequentemente revela bugs que os testes funcionais tradicionais não cobrem.

---

# 🧠 Dica forte para entrevistas

Uma pergunta comum:

> “Como você faz teste exploratório?”

Boa resposta:

- defino objetivo,
- exploro fluxos críticos,
- uso experiência e heurísticas,
- documento achados,
- priorizo riscos.

---

# 📚 Relação com CTFL

O CTFL associa teste exploratório com:

- experiência do testador,
- aprendizado contínuo,
- testes sem scripts rígidos,
- técnica de Error Guessing.