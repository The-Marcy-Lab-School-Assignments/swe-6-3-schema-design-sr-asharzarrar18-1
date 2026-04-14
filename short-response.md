# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**This table breaks a few normalization rules like 1NF, 2NF, and 3NF. It violates 1NF because the genres column has multiple values in one cell instead of just one value. It also violates 2NF and 3NF because things like patron_name, patron_email, book_title, and author_name depend on other columns instead of the main primary key. To fix this, I would split the data into separate tables like patrons, books, authors, and checkouts. I would also make a separate table for genres and connect it to books using a bridge (association) table. This would reduce repetition and make the data more organized and easier to manage.**

---

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**A one-to-many relationship is when one thing is connected to many other things, like one author writing many books. In a database, this is shown by putting a foreign key in the table on the “many” side, like author_id in the books table. A many-to-many relationship is when multiple things are connected to multiple things, like students taking multiple classes and classes having multiple students. This is handled using an association (bridge) table that connects the two tables with their IDs. The bridge table helps keep track of all the connections without repeating data.**

---

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Referential integrity means that relationships between tables stay valid and consistent. For example, a foreign key in one table must match a real primary key in another table. PostgreSQL enforces this using foreign key constraints, which stop you from inserting invalid data or deleting data that other tables depend on. Because of this, you have to create parent tables first before child tables that reference them. When dropping tables, you have to do the opposite and drop the child tables first. This prevents errors and keeps the database from breaking.**

---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**An association table needs a UNIQUE (col1, col2) constraint to make sure the same relationship is not added more than once. For example, it prevents the same user from being linked to the same item multiple times. Without it, you could end up with duplicate rows that don’t add any new information and mess up your results. Making each column individually UNIQUE would not work because it would only allow each value to appear once, which breaks how many-to-many relationships are supposed to work. The combined unique constraint makes sure only the pair is unique, not each value by itself.**

---
