# Aula 01 – Introdução a Bancos de Dados NoSQL

## 📌 O que é NoSQL?

NoSQL significa **Not Only SQL (Não apenas SQL)**.

São bancos de dados criados para lidar com:

* grande volume de dados
* alta escalabilidade
* dados não estruturados ou semiestruturados

Diferente dos bancos relacionais tradicionais, eles não dependem exclusivamente de tabelas.

---

## 💡 Por que surgiram?

Com o crescimento da internet e de grandes plataformas, os bancos relacionais começaram a apresentar limitações para lidar com:

* grandes quantidades de dados
* milhões de usuários simultâneos
* necessidade de expansão rápida

Por isso surgiram os bancos **NoSQL**, que são mais flexíveis.

---

## 🧩 Tipos de bancos NoSQL

### 🔑 Key-Value

Armazenam dados em pares de chave e valor.

Exemplo:

usuario123 → Livia
usuario124 → Ana

Exemplos de banco:

* Redis
* DynamoDB

---

### 📄 Document Store

Armazenam dados em documentos (geralmente JSON).

Exemplo:

{
"nome": "Livia",
"idade": 20,
"curso": "Engenharia de Software"
}

Exemplo de banco:

* MongoDB

---

### 📊 Column Family

Organizam os dados por colunas.

Muito usados em sistemas de Big Data.

Exemplos:

* Cassandra
* HBase

---

### 🕸️ Graph Database

Focados em **relacionamentos entre dados**.

Muito usados em:

* redes sociais
* sistemas de recomendação

Exemplo:

Livia → amiga → Ana
Ana → amiga → Julia
Livia → amiga → Ana
Ana → amiga → Julia
