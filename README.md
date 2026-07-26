# 🎬 Projeto: Banco de Dados Harry Potter em SQL

Este projeto demonstra como criar uma tabela com todos os filmes da série **Harry Potter**, incluindo a relação de sequência entre eles.  
O objetivo é praticar consultas com *self join*, mostrando cada filme ao lado do título da sua sequência.

---

## 🎨 Funcionalidades
- Criação da tabela `movies` com colunas para título, ano de lançamento e sequência.  
- Inserção de todos os filmes da saga Harry Potter.  
- Consulta com `LEFT OUTER JOIN` para listar cada filme junto com sua sequência (ou `NULL` se não houver).  

---

## 🧩 Código completo
```sql
-- Criação da tabela de filmes
CREATE TABLE movies (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT,
    released INTEGER,
    sequel_id INTEGER
);

-- Inserção dos filmes da série Harry Potter
INSERT INTO movies VALUES (1, "Harry Potter and the Philosopher's Stone", 2001, 2);
INSERT INTO movies VALUES (2, "Harry Potter and the Chamber of Secrets", 2002, 3);
INSERT INTO movies VALUES (3, "Harry Potter and the Prisoner of Azkaban", 2004, 4);
INSERT INTO movies VALUES (4, "Harry Potter and the Goblet of Fire", 2005, 5);
INSERT INTO movies VALUES (5, "Harry Potter and the Order of the Phoenix", 2007, 6);
INSERT INTO movies VALUES (6, "Harry Potter and the Half-Blood Prince", 2009, 7);
INSERT INTO movies VALUES (7, "Harry Potter and the Deathly Hallows – Part 1", 2010, 8);
INSERT INTO movies VALUES (8, "Harry Potter and the Deathly Hallows – Part 2", 2011, NULL);

-- Consulta: Mostrar cada filme ao lado de sua sequência
SELECT 
    m.title AS filme, 
    s.title AS sequencia
FROM movies m
LEFT OUTER JOIN movies s
    ON m.sequel_id = s.id;
