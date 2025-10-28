### Atividade autores e livros 

# 1. Criando a collection autor, e inserindo os documentos
db.autor.insertMany([
    {nome: "Machado de Assis", nacionalidade: "Brasileiro"},
    {nome: "George Orwell", nacionalidade: "Britânico"},
    {nome: "Clarice Lispector", nacionalidade: "Brasileira"},
    {nome: "J.K. Rowling", nacionalidade: "Britânica"},
    {nome: "Gabriel García Márquez", nacionalidade: "Colombiano"}
])

 ```js
 {
  "acknowledged": true,
  "insertedIds": {
    "0": {
      "$oid": "68fffc897bfb97e17854438c"
    },
    "1": {
      "$oid": "68fffc897bfb97e17854438d"
    },
    "2": {
      "$oid": "68fffc897bfb97e17854438e"
    },
    "3": {
      "$oid": "68fffc897bfb97e17854438f"
    },
    "4": {
      "$oid": "68fffc897bfb97e178544390"
    }
  }
}
 ```

# 2. Crianda a collection livro, e inserindo os documentos
db.livro.insertMany([
    {titulo: "Dom Casmurro", autor: "Machado de Assis", ano: 1899},
    {titulo: "1984", autor: "George Orwell ", ano: 1949},
    {titulo: "A Hora da Estrela", autor: "Clarice Lispector", ano: 1977},
    {titulo: "Harry Potter", autor: "J.K. Rowling", ano: 1997},
    {titulo: "Cem Anos de Solidão", autor: "Gabriel García Márquez", ano: 1967}
])

```js
{
  "acknowledged": true,
  "insertedIds": {
    "0": {
      "$oid": "68fffd35801a0dffe1b416a1"
    },
    "1": {
      "$oid": "68fffd35801a0dffe1b416a2"
    },
    "2": {
      "$oid": "68fffd35801a0dffe1b416a3"
    },
    "3": {
      "$oid": "68fffd35801a0dffe1b416a4"
    },
    "4": {
      "$oid": "68fffd35801a0dffe1b416a5"
    }
  }
}
```

# 3. Atualizando a document do livro aonde o titulo é Harry Potter
db.livro.updateOne(
    {titulo: "Harry Potter"},
    {$set:{ano: 1998}}
)

```js
{
  "acknowledged": true,
  "insertedId": null,
  "matchedCount": 0,
  "modifiedCount": 0,
  "upsertedCount": 0
}
```

# 4. Trazendo as documents, da collection livro 
db.livro.find({ano: {$lte: 1950}})

```js
[
  {
    "_id": {
      "$oid": "68fffd35801a0dffe1b416a1"
    },
    "titulo": "Dom Casmurro",
    "autor": "Machado de Assis",
    "ano": 1899
  },
  {
    "_id": {
      "$oid": "68fffd35801a0dffe1b416a2"
    },
    "titulo": "1984",
    "autor": "George Orwell ",
    "ano": 1949
  }
]
```

# 5. Trazendo as documents, da collection autor 
db.autor.find({nacionalidade: "Brasileiro"})

```js
[
  {
    "_id": {
      "$oid": "68fffc897bfb97e17854438c"
    },
    "nome": "Machado de Assis",
    "nacionalidade": "Brasileiro"
  }
]
```

# 6. listando as documents, da collection livro, agregada com autor

```js
[
  {
    "_id": {
      "$oid": "690004317b0b321af280b790"
    },
    "titulo": "Dom Casmurro",
    "autor": "Machado de Assis",
    "ano": 1899,
    "livros": [
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438c"
        },
        "nome": "Machado de Assis",
        "nacionalidade": "Brasileiro"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438d"
        },
        "nome": "George Orwell",
        "nacionalidade": "Britânico"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438e"
        },
        "nome": "Clarice Lispector",
        "nacionalidade": "Brasileira"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438f"
        },
        "nome": "J.K. Rowling",
        "nacionalidade": "Britânica"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e178544390"
        },
        "nome": "Gabriel García Márquez",
        "nacionalidade": "Colombiano"
      }
    ]
  },
  {
    "_id": {
      "$oid": "690004317b0b321af280b791"
    },
    "titulo": "1984",
    "autor": "George Orwell ",
    "ano": 1949,
    "livros": [
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438c"
        },
        "nome": "Machado de Assis",
        "nacionalidade": "Brasileiro"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438d"
        },
        "nome": "George Orwell",
        "nacionalidade": "Britânico"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438e"
        },
        "nome": "Clarice Lispector",
        "nacionalidade": "Brasileira"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438f"
        },
        "nome": "J.K. Rowling",
        "nacionalidade": "Britânica"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e178544390"
        },
        "nome": "Gabriel García Márquez",
        "nacionalidade": "Colombiano"
      }
    ]
  },
  {
    "_id": {
      "$oid": "690004317b0b321af280b792"
    },
    "titulo": "A Hora da Estrela",
    "autor": "Clarice Lispector",
    "ano": 1977,
    "livros": [
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438c"
        },
        "nome": "Machado de Assis",
        "nacionalidade": "Brasileiro"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438d"
        },
        "nome": "George Orwell",
        "nacionalidade": "Britânico"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438e"
        },
        "nome": "Clarice Lispector",
        "nacionalidade": "Brasileira"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438f"
        },
        "nome": "J.K. Rowling",
        "nacionalidade": "Britânica"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e178544390"
        },
        "nome": "Gabriel García Márquez",
        "nacionalidade": "Colombiano"
      }
    ]
  },
  {
    "_id": {
      "$oid": "690004317b0b321af280b793"
    },
    "titulo": "Harry Potter",
    "autor": "J.K. Rowling",
    "ano": 1997,
    "livros": [
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438c"
        },
        "nome": "Machado de Assis",
        "nacionalidade": "Brasileiro"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438d"
        },
        "nome": "George Orwell",
        "nacionalidade": "Britânico"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438e"
        },
        "nome": "Clarice Lispector",
        "nacionalidade": "Brasileira"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438f"
        },
        "nome": "J.K. Rowling",
        "nacionalidade": "Britânica"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e178544390"
        },
        "nome": "Gabriel García Márquez",
        "nacionalidade": "Colombiano"
      }
    ]
  },
  {
    "_id": {
      "$oid": "690004317b0b321af280b794"
    },
    "titulo": "Cem Anos de Solidão",
    "autor": "Gabriel García Márquez",
    "ano": 1967,
    "livros": [
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438c"
        },
        "nome": "Machado de Assis",
        "nacionalidade": "Brasileiro"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438d"
        },
        "nome": "George Orwell",
        "nacionalidade": "Britânico"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438e"
        },
        "nome": "Clarice Lispector",
        "nacionalidade": "Brasileira"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e17854438f"
        },
        "nome": "J.K. Rowling",
        "nacionalidade": "Britânica"
      },
      {
        "_id": {
          "$oid": "68fffc897bfb97e178544390"
        },
        "nome": "Gabriel García Márquez",
        "nacionalidade": "Colombiano"
      }
    ]
  }
]
```

### Atividade Clientes e Pedidos

# 1. Criando a collection cliente, e inserindo os documentos
db.cliente.insertMany([
    {nome: "Ana", cidade: "São Paulo"},
    {nome: "Bruno", cidade: "Rio de Janeiro"},
    {nome: "Carla", cidade: "Belo Horizonte"},
    {nome: "Daniel", cidade: "Curitiba"},
    {nome: "Elisa", cidade: "Porto Alegre"},
])

```js
{
    "acknowledged": true,
  "insertedIds": {
      "0": {
          "$oid": "6900032690bf889740d89fdc"
    },
    "1": {
        "$oid": "6900032690bf889740d89fdd"
    },
    "2": {
        "$oid": "6900032690bf889740d89fde"
    },
    "3": {
        "$oid": "6900032690bf889740d89fdf"
    },
    "4": {
        "$oid": "6900032690bf889740d89fe0"
    }
  }
}
```

# 2. Criando a collection pedido, e inserindo os documentos
db.pedido.insertMany([
    {cliente: "Ana",produto: "Notebook",valor: 3500},
    {cliente: "Bruno",produto: "Celular",valor: 1800},
    {cliente: "Carla",produto: "Tablet",valor: 1200},
    {cliente: "Daniel",produto: "Monitor",valor: 900},
    {cliente: "Elisa",produto: "Impressora",valor: 700}
])
```js
{
    "acknowledged": true,
  "insertedIds": {
      "0": {
          "$oid": "69000cfc879e45ac0aca9be6"
    },
    "1": {
        "$oid": "69000cfc879e45ac0aca9be7"
    },
    "2": {
        "$oid": "69000cfc879e45ac0aca9be8"
    },
    "3": {
        "$oid": "69000cfc879e45ac0aca9be9"
    },
    "4": {
        "$oid": "69000cfc879e45ac0aca9bea"
    }
  }
}
```

# 3. Atualizando o valor do document aonde o cliente é Daniel
db.pedido.updateOne(
    {cliente: "Daniel"},
    {$set: {valor: 950}}
)

```js
{
    "acknowledged": true,
  "insertedId": null,
  "matchedCount": 1,
  "modifiedCount": 1,
  "upsertedCount": 0
}
```

# 4.Listando as documents da collection pedido
db.pedido.find({valor: {$gt: 950}})

```js
[
    {
        "_id": {
            "$oid": "69000cfc879e45ac0aca9be6"
    },
    "cliente": "Ana",
    "produto": "Notebook",
    "valor": 3500
  },
  {
      "_id": {
          "$oid": "69000cfc879e45ac0aca9be7"
    },
    "cliente": "Bruno",
    "produto": "Celular",
    "valor": 1800
  },
  {
      "_id": {
          "$oid": "69000cfc879e45ac0aca9be8"
    },
    "cliente": "Carla",
    "produto": "Tablet",
    "valor": 1200
  }
]
```

# 5. listando as documents, da collection pedido, agregada com cliente
db.pedido.aggregate([
    {
        $lookup: {
          from: "cliente",
          localField: "nome",
          foreignField: "cliente",
          as: "pedidos"
        }
    }
])

```js
[
    {
        "_id": {
            "$oid": "69000cfc879e45ac0aca9be6"
    },
    "cliente": "Ana",
    "produto": "Notebook",
    "valor": 3500,
    "pedidos": [
        {
            "_id": {
                "$oid": "6900032690bf889740d89fdc"
        },
        "nome": "Ana",
        "cidade": "São Paulo"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fdd"
        },
        "nome": "Bruno",
        "cidade": "Rio de Janeiro"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fde"
        },
        "nome": "Carla",
        "cidade": "Belo Horizonte"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fdf"
        },
        "nome": "Daniel",
        "cidade": "Curitiba"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fe0"
        },
        "nome": "Elisa",
        "cidade": "Porto Alegre"
      }
    ]
  },
  {
      "_id": {
          "$oid": "69000cfc879e45ac0aca9be7"
    },
    "cliente": "Bruno",
    "produto": "Celular",
    "valor": 1800,
    "pedidos": [
        {
            "_id": {
                "$oid": "6900032690bf889740d89fdc"
        },
        "nome": "Ana",
        "cidade": "São Paulo"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fdd"
        },
        "nome": "Bruno",
        "cidade": "Rio de Janeiro"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fde"
        },
        "nome": "Carla",
        "cidade": "Belo Horizonte"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fdf"
        },
        "nome": "Daniel",
        "cidade": "Curitiba"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fe0"
        },
        "nome": "Elisa",
        "cidade": "Porto Alegre"
      }
    ]
  },
  {
      "_id": {
          "$oid": "69000cfc879e45ac0aca9be8"
    },
    "cliente": "Carla",
    "produto": "Tablet",
    "valor": 1200,
    "pedidos": [
        {
            "_id": {
                "$oid": "6900032690bf889740d89fdc"
        },
        "nome": "Ana",
        "cidade": "São Paulo"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fdd"
        },
        "nome": "Bruno",
        "cidade": "Rio de Janeiro"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fde"
        },
        "nome": "Carla",
        "cidade": "Belo Horizonte"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fdf"
        },
        "nome": "Daniel",
        "cidade": "Curitiba"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fe0"
        },
        "nome": "Elisa",
        "cidade": "Porto Alegre"
      }
    ]
  },
  {
      "_id": {
          "$oid": "69000cfc879e45ac0aca9be9"
    },
    "cliente": "Daniel",
    "produto": "Monitor",
    "valor": 950,
    "pedidos": [
        {
            "_id": {
                "$oid": "6900032690bf889740d89fdc"
        },
        "nome": "Ana",
        "cidade": "São Paulo"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fdd"
        },
        "nome": "Bruno",
        "cidade": "Rio de Janeiro"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fde"
        },
        "nome": "Carla",
        "cidade": "Belo Horizonte"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fdf"
        },
        "nome": "Daniel",
        "cidade": "Curitiba"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fe0"
        },
        "nome": "Elisa",
        "cidade": "Porto Alegre"
      }
    ]
  },
  {
      "_id": {
          "$oid": "69000cfc879e45ac0aca9bea"
    },
    "cliente": "Elisa",
    "produto": "Impressora",
    "valor": 700,
    "pedidos": [
        {
            "_id": {
                "$oid": "6900032690bf889740d89fdc"
        },
        "nome": "Ana",
        "cidade": "São Paulo"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fdd"
        },
        "nome": "Bruno",
        "cidade": "Rio de Janeiro"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fde"
        },
        "nome": "Carla",
        "cidade": "Belo Horizonte"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fdf"
        },
        "nome": "Daniel",
        "cidade": "Curitiba"
      },
      {
          "_id": {
              "$oid": "6900032690bf889740d89fe0"
        },
        "nome": "Elisa",
        "cidade": "Porto Alegre"
      }
    ]
  }
]
```
### Atividade Filmes, Atores e Estúdios

# 1. Criando a collection filme, e inserindo as documents
db.filme.insertMany([
    {titulo: "O Grande Golpe", ano: 2005,genero: "Ação", estudio: "CineMax"},
    {titulo: "Amor em Paris", ano: 2010,genero: "Romance", estudio: "Lumière"},
    {titulo: "Mistério na Neve", ano: 2018,genero: "Suspense", estudio: "CineMax"},
    {titulo: "Aventura Submarina", ano: 2022,genero: "Aventura", estudio: "Oceanic"},
    {titulo: "O Código Perdido", ano: 2015,genero: "Mistério", estudio: "Lumière"}
])

```js
{
  "acknowledged": true,
  "insertedIds": {
    "0": {
      "$oid": "6900108370cb9635a07d2cb4"
    },
    "1": {
      "$oid": "6900108370cb9635a07d2cb5"
    },
    "2": {
      "$oid": "6900108370cb9635a07d2cb6"
    },
    "3": {
      "$oid": "6900108370cb9635a07d2cb7"
    },
    "4": {
      "$oid": "6900108370cb9635a07d2cb8"
    }
  }
}
```


# 2. Criando a collection ator, e inserindo as documents
db.ator.insertMany([
    {nome: "João Silva ", idade: 35, filme: "O Grande Golpe"},
    {nome: "Maria Costa ", idade: 28, filme: "Amor em Paris"},
    {nome: "Pedro Martins", idade: 42, filme: "Mistério na Neve"},
    {nome: "Ana Ribeiro", idade: 30, filme: "Aventura Submarina"},
    {nome: "Lucas Andrade", idade: 33, filme: "O Código Perdido"}
])

```js
{
  "acknowledged": true,
  "insertedIds": {
    "0": {
      "$oid": "690012050da9aebbd5caa8f7"
    },
    "1": {
      "$oid": "690012050da9aebbd5caa8f8"
    },
    "2": {
      "$oid": "690012050da9aebbd5caa8f9"
    },
    "3": {
      "$oid": "690012050da9aebbd5caa8fa"
    },
    "4": {
      "$oid": "690012050da9aebbd5caa8fb"
    }
  }
}
```

# 3. Criando a collection estudio, e inserindo as documents
db.estudio.insertMany([
    {nome: "CineMax", sede: "São Paulo", fundado: 1998},
    {nome: "Lumière", sede: "Rio de Janeiro", fundado: 2005},
    {nome: "Oceanic", sede: "Recife", fundado: 2012}
])

```js
{
  "acknowledged": true,
  "insertedIds": {
    "0": {
      "$oid": "6900129a22434de1869a4f95"
    },
    "1": {
      "$oid": "6900129a22434de1869a4f96"
    },
    "2": {
      "$oid": "6900129a22434de1869a4f97"
    }
  }
}
```

# 4. Atualizando a document na collection filme
db.filme.updateOne(
    {titulo: "O Código Perdido"},
    {$set: {genero: "Ação"}}
)

```js
{
  "acknowledged": true,
  "insertedId": null,
  "matchedCount": 1,
  "modifiedCount": 1,
  "upsertedCount": 0
}
```

# 5. Listando as documents na collection filme, aonde o ano é maior que 2010
db.filme.find({ano: {$gt: 2010}})

```js
[
  {
    "_id": {
      "$oid": "6900108370cb9635a07d2cb6"
    },
    "titulo": "Mistério na Neve",
    "ano": 2018,
    "genero": "Suspense",
    "estudio": "CineMax"
  },
  {
    "_id": {
      "$oid": "6900108370cb9635a07d2cb7"
    },
    "titulo": "Aventura Submarina",
    "ano": 2022,
    "genero": "Aventura",
    "estudio": "Oceanic"
  },
  {
    "_id": {
      "$oid": "6900108370cb9635a07d2cb8"
    },
    "titulo": "O Código Perdido",
    "ano": 2015,
    "genero": "Ação",
    "estudio": "Lumière"
  }
]
```

# 6. Listando as documents na collection estudio, aonde a fundação é menor que 2010
db.estudio.find({fundado: {$lt: 2010}})

```js
[
  {
    "_id": {
      "$oid": "6900129a22434de1869a4f95"
    },
    "nome": "CineMax",
    "sede": "São Paulo",
    "fundado": 1998
  },
  {
    "_id": {
      "$oid": "6900129a22434de1869a4f96"
    },
    "nome": "Lumière",
    "sede": "Rio de Janeiro",
    "fundado": 2005
  }
]
```

# 7. listando as documents, da collection filme, agregada com estudio e ator
db.filme.aggregate([
    {
        $lookup: {
          from: "estudio",
          localField: "estudio",
          foreignField: "nome",
          as: "estudios"
        },
        $lookup: {
          from: "ator",
          localField: "titulo",
          foreignField: "filme",
          as: "atores"
        }
    }
])

```js
[
  {
    "_id": {
      "$oid": "6900108370cb9635a07d2cb4"
    },
    "titulo": "O Grande Golpe",
    "ano": 2005,
    "genero": "Ação",
    "estudio": "CineMax",
    "atores": [
      {
        "_id": {
          "$oid": "690012050da9aebbd5caa8f7"
        },
        "nome": "João Silva ",
        "idade": 35,
        "filme": "O Grande Golpe"
      }
    ]
  },
  {
    "_id": {
      "$oid": "6900108370cb9635a07d2cb5"
    },
    "titulo": "Amor em Paris",
    "ano": 2010,
    "genero": "Romance",
    "estudio": "Lumière",
    "atores": [
      {
        "_id": {
          "$oid": "690012050da9aebbd5caa8f8"
        },
        "nome": "Maria Costa ",
        "idade": 28,
        "filme": "Amor em Paris"
      }
    ]
  },
  {
    "_id": {
      "$oid": "6900108370cb9635a07d2cb6"
    },
    "titulo": "Mistério na Neve",
    "ano": 2018,
    "genero": "Suspense",
    "estudio": "CineMax",
    "atores": [
      {
        "_id": {
          "$oid": "690012050da9aebbd5caa8f9"
        },
        "nome": "Pedro Martins",
        "idade": 42,
        "filme": "Mistério na Neve"
      }
    ]
  },
  {
    "_id": {
      "$oid": "6900108370cb9635a07d2cb7"
    },
    "titulo": "Aventura Submarina",
    "ano": 2022,
    "genero": "Aventura",
    "estudio": "Oceanic",
    "atores": [
      {
        "_id": {
          "$oid": "690012050da9aebbd5caa8fa"
        },
        "nome": "Ana Ribeiro",
        "idade": 30,
        "filme": "Aventura Submarina"
      }
    ]
  },
  {
    "_id": {
      "$oid": "6900108370cb9635a07d2cb8"
    },
    "titulo": "O Código Perdido",
    "ano": 2015,
    "genero": "Ação",
    "estudio": "Lumière",
    "atores": [
      {
        "_id": {
          "$oid": "690012050da9aebbd5caa8fb"
        },
        "nome": "Lucas Andrade",
        "idade": 33,
        "filme": "O Código Perdido"
      }
    ]
  }
]
```