# orm

Simple, database-agnostic ORM and query builder for Kraken. Works out of the box with **SQLite** and **PostgreSQL**, and lets any other relational database plug in by implementing the `Driver` trait. Plain Kraken structs go in and come out with zero macros or manual row mapping.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-orm
```

## Example

```kraken
import "orm"

struct User {
    id: int
    name: str
    email: str
    age: int
    active: bool
    tags: [str]
}

fn main() fails str {
    // Switch between SQLite and PostgreSQL by changing one line:
    let mut db = try orm.memory()
    // let mut db = try orm.postgres("postgres://postgres:secret@127.0.0.1:5432/mydb")

    let schema = orm.table("users")
        .id("id")
        .text("name")
        .unique_text("email")
        .int("age")
        .bool("active")
        .json("tags")
    try db.create_table(&schema)

    // Auto-increment insert returns the new ID
    let id = try db.create("users", &User(
        id: 0,
        name: str("Ada"),
        email: str("ada@example.com"),
        age: 36,
        active: true,
        tags: [str("admin"), str("founder")],
    ))

    // Query back typed structs directly
    let ada: User? = try db.find("users", id)
    let adults: [User] = try db.get(
        &orm.from("users")
            .where_eq("active", true)
            .where_gt("age", 18)
            .order_asc("name")
            .limit(10),
    )

    // Update, delete, count, and auto-rollback transactions
    let _ = try db.update(&orm.from("users").where_eq("id", id).set("age", 37))
    try db.tx(|tx| {
        let _ = try tx.delete(&orm.from("users").where_eq("active", false))
    })
    print(ada.is_some(), adults.len(), try db.count("users"))
}
```

## Features

- **Zero-boilerplate struct mapping:** `insert`, `create` (auto-ID), `insert_many`, `save` (upsert), `find`, `find_by`, `all`, `get`, `first`, `one` work on any plain Kraken struct.
- **Database-agnostic `Driver` trait:** Ships with `SqliteDriver` (`orm.sqlite`, `orm.memory`) and `PgDriver` (`orm.postgres`, `orm.postgres_config`), and accepts any custom driver via `orm.open(my_driver)`.
- **Fluent, SQL-injection-safe query builder (`orm.from`):** `select`, `distinct`, `where_eq`/`ne`/`gt`/`gte`/`lt`/`lte`/`like`/`in`/`null`/`not_null`/`raw`, `join`, `left_join`, `group_by`, `order_asc`/`desc`, `limit`, `offset`, `page`, and `set`/`set_null`.
- **Portable schema builder & migrations:** `orm.table("...")` generates SQLite or PostgreSQL DDL automatically (including foreign keys and indexes), and `db.migrate(&migrations)` tracks applied migrations idempotently inside transactions.
- **Transactions & raw SQL escape hatch:** `db.tx(|tx| ...)` commits on success and rolls back automatically on error; `db.raw_query`, `db.raw_exec`, and `db.raw_as[T]` support `?` placeholders rewritten per dialect.

## What it refuses

- **`delete` and `update` without a condition.** A forgotten `where_eq` would change every row. `db.delete_all("users")` deletes them all, and `.every_row()` in a query says the same for an update.
- **`limit`, `offset`, `join`, `group_by` and `distinct` in a `delete` or `update`.** Until 0.1, they were left out without a word, so `delete` with `limit(1)` deleted every row.
- **An order direction other than `"asc"` or `"desc"`.** Until 0.1, `order_by("name", "descending")` sorted upward.

A transaction whose commit fails is rolled back, so that the next one can start. Until 0.1, it stayed open, and what came
after it was never saved.

In raw SQL (`where_raw`, `raw_query` and `raw_exec`), a `?` in quotes or in a comment is no parameter, and letters such as
`é` stay. Until 0.1, both were changed.

`where_eq("note", none)` looks for an empty field, as `where_null("note")` does. So does a `none` in `where_in`: until 0.1,
it found nothing.

A `tx`, or an `insert_many`, inside a `tx` is a savepoint: an error in it undoes only what it did, and the outer `tx` goes on.
Until 0.1, the inner one failed, because a database can't start a transaction inside another one.

`create_table` doesn't change indexes that are there. If an `index` becomes a `unique_index` with the same columns later, drop
the old one first, for example in a migration. Otherwise the unique one is left out.

## License

[MIT](LICENSE)
