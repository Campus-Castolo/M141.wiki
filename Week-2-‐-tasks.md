

| Tätigkeit                        | SQL-Befehl                                              | Grp | Destruktiv |
|----------------------------------|---------------------------------------------------------|-----|------------|
| 1) alle Daten einer Tabelle anzeigen       | `SELECT * FROM table_name;`                               | DQL | Nein       |
| 2) Datenbank auswählen                    | `USE database_name;`                                      | DCL | Nein       |
| 3) eine neue Datenbank erstellen           | `CREATE DATABASE database_name;`                           | DDL | Nein       |
| 4) eine neue Tabelle erstellen             | `CREATE TABLE table_name (column1 datatype, column2 datatype, ...);` | DDL | Nein       |
| 5) eine Tabelle löschen                    | `DROP TABLE table_name;`                                   | DDL | Ja         |
| 6) Tabellenstruktur kontrollieren          | `DESCRIBE table_name;` or `SHOW COLUMNS FROM table_name;`  | DQL | Nein       |
| 7) Datenbanken anzeigen                    | `SHOW DATABASES;`                                         | DCL | Nein       |
| 8) Tabellen einer DB anzeigen              | `SHOW TABLES;`                                            | DCL | Nein       |
| 9) Daten in eine Tabelle eintragen         | `INSERT INTO table_name (column1, column2, ...) VALUES (value1, value2, ...);` | DML | Nein       |
| 10) Daten in einer Tabelle ändern           | `UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;` | DML | Nein       |
| 11) Daten in einer Tabelle löschen          | `DELETE FROM table_name WHERE condition;`                 | DML | Ja         |
| 12) einen Index löschen                    | `DROP INDEX index_name ON table_name;`                     | DDL | Ja         |
| 13) einen Index erstellen                  | `CREATE INDEX index_name ON table_name (column1, column2, ...);` | DDL | Nein       |
| 14) Spalte in einer Tabelle löschen        | `ALTER TABLE table_name DROP COLUMN column_name;`          | DDL | Ja         |

