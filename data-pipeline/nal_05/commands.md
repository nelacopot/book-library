Preverjanje vozlišč

TRINO UI: ***http://localhost:8080/ui/***

```
SELECT * FROM system.runtime.nodes;
```

Preverjanje katalogov
```
SHOW CATALOGS;
```

Sheme v MongoDB
```
SHOW SCHEMAS FROM mongodb;
```
```
SHOW TABLES FROM mongodb.test;
```

Preverjanje shem v Iceberg
```
SHOW SCHEMAS FROM iceberg;
```
```
SHOW TABLES FROM iceberg.information_schema;
SHOW TABLES FROM iceberg.system;
```

Preverjanje strukture tabel
```
DESCRIBE mongodb.test.books;
DESCRIBE mongodb.test.authors;

DESCRIBE iceberg.system.iceberg_tables;
```

### Osnovna poizvedba MongoDB
```
SELECT *
FROM mongodb.test.books;
LIMIT 10;
```

### Osnovna poizvedba Iceberg
```
SELECT *
FROM iceberg.information_schema.tables
LIMIT 10;
```

### MongoDB
Izpis knjig

```
SELECT title, createdat
FROM mongodb.test.books
LIMIT 10;
```

Izpis avtorjev

```
SELECT firstname, lastname
FROM mongodb.test.authors
LIMIT 10;
```


Preverjanje števila knjig

```
SELECT COUNT(*) AS total_books
FROM mongodb.test.books;
```


Preverjanje števila avtorjev

```
SELECT COUNT(*) AS total_authors
FROM mongodb.test.authors;
```

### Iceberg

Pridobitev tabel iz shem
```
SHOW TABLES FROM iceberg.silver;
SHOW TABLES FROM iceberg.gold;
SHOW TABLES FROM iceberg.mongodb_atlas;
SHOW TABLES FROM iceberg.openlibrary;
```

Pridobitev posamezne tabele
```
DESCRIBE iceberg.gold.author_book_summary;
```

Poizvedba
```
SELECT *
FROM iceberg.silver.mongodb_authors
LIMIT 10;
```

10 avtorjev z največ knjigami
```
SELECT
    full_name,
    book_count,
    book_titles
FROM iceberg.gold.author_book_summary
ORDER BY book_count DESC
LIMIT 10;
```

Primerjava MongoDB in Iceberg
```
SELECT
    (SELECT COUNT(*) FROM mongodb.test.books) AS mongo_books,
    (SELECT COUNT(*) FROM iceberg.silver.mongodb_books) AS iceberg_books;
```

Ali ima tabela snapshote
```
SELECT *
FROM iceberg.silver."mongodb_books$snapshots"
ORDER BY committed_at DESC;
```


Branje starega snapshota
```
SELECT COUNT(*)
FROM iceberg.silver.mongodb_books
FOR VERSION AS OF 2449144523909803959;
```

Branje trenutnega snapshota
```
SELECT COUNT(*)
FROM iceberg.silver.mongodb_books;
```

### Particioniranje
```
SHOW CREATE TABLE iceberg.gold.openlibrary_year_summary;
```

```
SELECT *
FROM iceberg.gold."openlibrary_year_summary$partitions"
LIMIT 10;
```

Poizvedba s filtrom particije
```
SELECT *
FROM iceberg.gold.openlibrary_year_summary
WHERE first_publish_year = 2018;
```

Dokaz da se upošteval filter
```
EXPLAIN
SELECT *
FROM iceberg.gold.openlibrary_year_summary
WHERE first_publish_year = 2018;
```

### Federirana poizvedba

```
SELECT
    a.firstname,
    a.lastname,
    s.book_count,
    s.book_titles
FROM mongodb.test.authors a
JOIN iceberg.gold.author_book_summary s
    ON a.firstname = s.first_name
   AND a.lastname = s.last_name
WHERE a.lastname = 'Cankar'
  AND s.last_name = 'Cankar';
```

Načrt izvajanja

```
EXPLAIN (TYPE DISTRIBUTED)
SELECT
    a.firstname,
    a.lastname,
    s.book_count,
    s.book_titles
FROM mongodb.test.authors a
JOIN iceberg.gold.author_book_summary s
    ON a.firstname = s.first_name
   AND a.lastname = s.last_name
WHERE a.lastname = 'Cankar'
  AND s.last_name = 'Cankar';
```

### Sklep federirane poizvedbe

- Firstname, lastname: MongoDB z Projection Pushdown
- lastname = "Cankar": MongoDB z Predicate Pushdown
- Izbira first_name, last_name, book_count, book_titles: Iceberg z Projection Pushdown
- lastname = "Cankar": Iceberg z Predicate Pushdown 
- JOIN: Trino