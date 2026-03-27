# miniguia-estudos-notebooklm
Caderno temático de estudo usando NotebookLM para Inteligência Artificial e aprendizagem ativa.

# Caderno Temático – FastAPI

**Tema:** FastAPI – Desenvolvimento de APIs RESTful Assíncronas  
**Curso:** Luizalabs - Back-end com Python - 2° Edição  
**Autor:** Kaua Lucas Santos Franca 
**Data:** 27/03/2026

---

## 1. Contexto e Objetivos

Neste caderno, meu objetivo é explorar o uso do **FastAPI** para criar APIs modernas e assíncronas, aplicando boas práticas de desenvolvimento, autenticação JWT e documentação automática OpenAPI.  
Objetivos específicos:

- Compreender os conceitos fundamentais do FastAPI
- Criar endpoints assíncronos e seguros
- Documentar e testar APIs com Swagger
- Criar prompts reutilizáveis para estudo e revisão futura

---

## 2. Curadoria de Fontes

Fontes selecionadas para estudo e referência:

1. [Documentação oficial do FastAPI](https://fastapi.tiangolo.com/)  
2. [Pydantic – Validação de Dados](https://pydantic-docs.helpmanual.io/)  
3. PDF: *Guia de JWT e autenticação em APIs*  
4. Artigo: *Construindo APIs assíncronas com Python*  
5. [SQLite assíncrono com SQLAlchemy](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)

---

## 3. Engenharia de Prompts e "Cicatrizes"

### Prompt 1
**Pergunta inicial:**  
*"Explique FastAPI passo a passo em português."*  

**Resultado obtido:**  
A IA retornou explicações básicas sobre endpoints, mas sem exemplos práticos.  

**Ajuste realizado:**  
*"Explique FastAPI com exemplos de endpoints assíncronos, autenticação JWT e SQLite assíncrono."*  

**Observações:**  
- Necessário detalhar a criação de endpoints assíncronos
- Ajustes para incluir exemplos práticos de CRUD

### Prompt 2
**Pergunta inicial:**  
*"Como criar autenticação JWT em FastAPI?"*  

**Resultado obtido:**  
Resposta parcial sem integração com banco de dados.  

**Ajuste realizado:**  
*"Explique passo a passo a implementação de JWT em FastAPI com SQLAlchemy Async e SQLite."*  

---

## 4. Miniguia de Estudo (Entrega Final)

### 4.1 Resumos Estruturados
- **FastAPI**: Framework moderno para APIs, suporta async, tipagem, documentação automática.  
- **Endpoints**: Funções que respondem a requisições HTTP (GET, POST, PUT, DELETE).  
- **Request Body e Query Parameters**: Como receber dados do cliente.  
- **Pydantic**: Validação de dados e schemas.  
- **Autenticação JWT**: Segurança de endpoints usando tokens.

### 4.2 Glossário de Conceitos
- **Asynchronous (async)**: Permite lidar com múltiplas requisições simultaneamente sem travar a aplicação.  
- **Dependency Injection**: Método de injetar dependências (ex: sessão de banco de dados) nos endpoints.  
- **CRUD**: Create, Read, Update, Delete – operações básicas de persistência de dados.  
- **OpenAPI/Swagger**: Documentação automática e interativa da API.

### 4.3 Prompts Reutilizáveis
- Prompt 1: *"Exemplo de API assíncrona em FastAPI com SQLite e SQLAlchemy"*.  
- Prompt 2: *"Como implementar autenticação JWT em FastAPI"*.  
- Prompt 3: *"Exemplos de validação de Request Body usando Pydantic"*.  
- Prompt 4: *"Como criar endpoints GET, POST, PUT, DELETE assíncronos em FastAPI"*.  

---

## 5. Observações e Cicatrizes

- Inicialmente, prompts geravam respostas muito gerais.
- Necessário detalhar **exemplos de código assíncrono**.
- Registro de testes e ajustes de prompts ajudou a consolidar o aprendizado.
- Recomenda-se salvar as respostas mais úteis para revisões futuras.

---

## 6. Conclusão

Este caderno demonstra como a IA pode ser usada como ferramenta de **aprendizagem ativa** em FastAPI.  
Todo o material, prompts e resumos podem ser reutilizados para **criação de APIs assíncronas, autenticação JWT e manipulação de dados em Python**.
