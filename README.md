# API de Musica- WebAPI

Está é uma API RESTful desenvolvida para o gerenciamento de informações de carros, utilizando **pythom** e **flask**. A API permite criar, ler, atualizar e excluir carros, com validação dos dados utilizando a biblioteca **Joi**.

Este é um projeto inicial de CRUD (Create, Read, Update, Delete),que será expandido no futuro. Este é apenas o escopo inical.

## Funcionalidades

- **GET /**: Retorna a lista completa de carros.
- **POST /**: Adiciona um novo carro à lista.
- **PUT /:sigla**: Atualiza as informações de um carro específico, identificado pela sigla.
- **DELETE /:sigla**: Remove um carro específico pela sigla.

## Estrutura do Projeto

- **app.py**: Arquivo principal que configura o servidor Express e as rotas da API.
- **musica_controllers.py**: Contém a lista de musicas (dados fictícios).
- **musica_models.py**: Contém as validações Joi para os dados das musicas.
- **musica_routes.py**
**db.py**
## Endpoints

### 1. **GET /**

Retorna a lista completa de musicas disponíveis.

#### Exemplo de Resposta:

```json
[
  {
    "nome": "Nosso Momento",
    "artista": "Vulgo FK",
    "genero": "Hip Hop/Rap"
  
  },
  {
    "nome": "Nosso Momento",
    "artista": "Vulgo FK",
    "genero": "Hip Hop/Rap"
  }
]
```
### 2. **GET /:sigla**

Retorna as informações de uma musica específica, identifado pela sigla.

### Exemplo de Requisição:

`GET /FER`

### Exemplo de Resposta:

```json
{
  "nome": "Morrer de Amor",
    "artista": "Vulgo FK",
    "genero": "Hip Hop/Rap"
}
```
### 3. **POST /**

Adiciona uma nova musica à lista.

#### Exemplo de Requisição:

`POST \`

**Content-Type:** application/json

```json
{
   "nome": "Ballena",
    "artista": "Vulgo FK",
    "genero": "Hip Hop/Rap"
}
```

#### Exemplo de Resposta:

```json
{
    "nome": "Ta tarde",
    "artista": "Vulgo FK",
    "genero": "Hip Hop/Rap"
}
```

### 4. **PUT /:sigla**

Atualiza as informações de uma musica específica.

#### Exemplo de Requisição:

`PUT /FK`

**Content-Type:** application/json

```json
{
  "genero": "Hip Hop"
}
```

#### Exemplo de resposta:

```json
{
   "nome": "Oi,Como Ce Ta?",
    "artista": "Vulgo FK",
    "genero": "Hip Hop/Rap"
}
```

### 5. **DELETE /:sigla**

Remove uma musica específica pela sigla.

#### Exemplo de Requisição:

`DELETE /FK`

#### Exemplo de Resposta:

```json
{
    "nome": "Nosso Momento",
    "artista": "Vulgo FK",
    "genero": "Hip Hop/Rap"
}
```

## Como Rodar o Projeto

1. **Clone este repositório:**

  ```bash
  git clone https://github.com/seu-usuario/nome-do-repositorio.git
  ```

2. **Instale as dependências:**

  Navegue até o diretório do projeto e execute o comando:

  ```bash
  npm install
  ```
3. **Inicie o servidor**
  Após a instalação das dependências, inicie o servidor:

  ```bash
  node ./app.js
  ```
4. **Acesse a API**

A API está disponível em [http://localhost:3000]

## Validações 

Os dados enviados para API são validados com **Joi** para garantir que todos os campos sejam fornecidos corretamente. As validações incluem:

- O nome da musica deve ter pelo menos 3 caracteres.
- A Sigla deve ter exatamente 3 caracteres.
- O nome, artista e genero devem ser números válidos.
- Durante a atualização, pelo menos um campo precisa ser fornecido.

Dicas:
https://dillinger.io/ - Para ler a formatação na Web, antes de subir no Git
https://readme.so/pt/editor - Para fazer "Automatico" somente editando

## Autor

Desenvolvido por Maria Zoratti e Maria Lopes 