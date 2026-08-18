# API Connect

API REST desenvolvida em Python com o microframework Flask, criada como MVP (Minimum Viable Product) para o gerenciamento de contatos de uma startup fictícia. A aplicação simula a persistência de dados em memória (sem banco de dados), permitindo o cadastro, a listagem, a busca, a atualização e a remoção de contatos por meio de requisições HTTP.

## Objetivo

Fornecer um backend simples e funcional que sirva como ponto de partida para integração com um front-end ou com outras ferramentas de teste de API (Postman, Insomnia, Thunder Client), demonstrando boas práticas de arquitetura REST, separação de responsabilidades (rotas e dados) e padronização de respostas em JSON.

## Tecnologias utilizadas

- **Python 3** — linguagem principal do projeto
- **Flask** — microframework para criação das rotas HTTP
- **Flask-CORS** — middleware para permitir requisições de origens diferentes (CORS)
- **venv** — ambiente virtual para isolamento das dependências

## Estrutura do projeto

```
contatos_api/
├── app.py                 # Ponto de entrada da aplicação
├── requirements.txt       # Dependências do projeto
├── data/
│   └── contatos.py        # Simulação de persistência em memória
└── routes/
    └── contatos.py        # Rotas HTTP (GET, POST, PUT, DELETE)
```

## Como executar localmente

**1. Clone o repositório**
```bash
git clone https://github.com/paulocotrimprofissional/api-connect-paulo-cotrim.git
cd api-connect-paulo-cotrim
```

**2. Crie e ative o ambiente virtual**

Windows (PowerShell):
```bash
python -m venv venv
venv\Scripts\activate
```

Linux/macOS:
```bash
python3 -m venv venv
source venv/bin/activate
```

**3. Instale as dependências**
```bash
pip install -r requirements.txt
```

**4. Execute a aplicação**
```bash
python app.py
```

O servidor será iniciado em `http://localhost:5000`.

## Endpoints disponíveis

| Método | Rota              | Descrição                          | Corpo da requisição (JSON)              | Sucesso        | Erro                          |
|--------|-------------------|-------------------------------------|-------------------------------------------|----------------|--------------------------------|
| GET    | `/contatos`       | Lista todos os contatos cadastrados | —                                          | `200 OK`       | —                               |
| GET    | `/contatos/<id>`  | Busca um contato pelo ID            | —                                          | `200 OK`       | `404 Not Found` (ID inexistente) |
| POST   | `/contatos`       | Cadastra um novo contato            | `{ "nome": "string", "email": "string" }` | `201 Created`  | `400 Bad Request` (campos ausentes/vazios) |
| PUT    | `/contatos/<id>`  | Atualiza um contato existente       | `{ "nome": "string", "email": "string" }` | `200 OK`       | `404 Not Found` (ID inexistente) |
| DELETE | `/contatos/<id>`  | Remove um contato existente         | —                                          | `200 OK`       | `404 Not Found` (ID inexistente) |

### Exemplo — Cadastro com sucesso

**Requisição:** `POST /contatos`
```json
{
  "nome": "Maria Silva",
  "email": "maria@teste.com"
}
```

**Resposta (201 Created):**
```json
{
  "data": {
    "id": 4,
    "nome": "Maria Silva",
    "email": "maria@teste.com"
  }
}
```

### Exemplo — Falha de validação

**Requisição:** `POST /contatos`
```json
{
  "nome": "Joao Souza"
}
```

**Resposta (400 Bad Request):**
```json
{
  "error": "O campo 'email' é obrigatório e não pode estar vazio."
}
```

### Exemplo — Busca por ID inexistente

**Requisição:** `GET /contatos/999`

**Resposta (404 Not Found):**
```json
{
  "erro": "Contato com ID 999 não encontrado."
}
```

## Autor

Paulo César Cotrim
