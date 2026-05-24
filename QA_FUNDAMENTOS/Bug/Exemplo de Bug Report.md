
---

# 🐞 Exemplo de Bug Report

## Título

Erro ao realizar login com credenciais válidas no ambiente de homologação

---

## ID

BUG-1024

---

## Ambiente

- Ambiente: Homologação
- Aplicação Web
- Navegador: Chrome 125
- Sistema Operacional: Windows 11
- Versão da aplicação: v2.8.0

---

## Pré-condições

- Usuário cadastrado e ativo no sistema
- API de autenticação disponível

---

## Passos para reproduzir

1. Acessar a tela de login
2. Inserir e-mail válido: `teste@email.com`
3. Inserir senha válida
4. Clicar no botão **Entrar**

---

## Resultado esperado

Usuário deve ser autenticado e redirecionado para a dashboard principal.

---

## Resultado atual

Sistema apresenta mensagem:

> “Erro interno do servidor”

No console da aplicação é retornado erro HTTP 500.

---

## Frequência

100% das tentativas

---

## Severidade

Alta

---

## Prioridade

Alta

---

## Evidências

- Screenshot anexado
- Log da API anexado
- Console do navegador capturado

---

## Observações

O problema começou após o deploy da versão v2.8.0 realizado em 16/05/2026.

---

# 🧠 Exemplo mais resumido (modelo usado no dia a dia)

|Campo|Informação|
|---|---|
|Título|Erro 500 ao realizar login|
|Ambiente|Homologação / Chrome 125|
|Passos|Inserir usuário e senha válidos|
|Esperado|Login realizado com sucesso|
|Atual|Retorno HTTP 500|
|Severidade|Alta|
|Prioridade|Alta|

---

# 🛠️ Como isso ficaria no Jira

## Summary

Erro 500 ao realizar login com usuário válido

## Description

Ao tentar autenticar com credenciais válidas, o sistema retorna erro HTTP 500 e impede acesso à dashboard.

## Steps to Reproduce

1. Abrir tela de login
2. Inserir usuário válido
3. Clicar em Entrar

## Expected Result

Usuário autenticado com sucesso

## Actual Result

Erro HTTP 500 retornado pela API
