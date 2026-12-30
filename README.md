# personal_db

A small relational database built from scratch in C++, one piece at a time.

This is a learning project. The aim isn't to compete with SQLite or Postgres. It's to understand how they work by building a simpler version of each part myself. It starts as a very primitive RDBMS and grows in stages, with each stage adding one real database design idea.

## Goals

- **Get better at C++:** memory and object lifetimes (RAII, smart pointers), binary file I/O, templates, the standard library, and organizing a multi-file project.
- **Understand how databases work inside:** how a SQL string becomes bytes on disk and comes back as rows.
- **Learn the design patterns behind database performance:** pages, B-trees, buffer pools, indexes, query plans, write-ahead logging, and concurrency control.
- **Build it in stages:** every milestone should compile, run, and be testable before the next one starts.

## Architecture (target)

When the project is mature, the system should look roughly like this. Early milestones build only the bottom and top layers, and the middle fills in over time.

```
            ┌───────────────────────────┐
  input ──▶ │  REPL / CLI               │  read a line, dispatch it
            ├───────────────────────────┤
            │  Tokenizer + Parser       │  SQL text ──▶ AST
            ├───────────────────────────┤
            │  Planner / Optimizer      │  AST ──▶ query plan
            ├───────────────────────────┤
            │  Executor                 │  runs the plan (iterator model)
            ├───────────────────────────┤
            │  Access Methods           │  table heap, B-tree indexes, cursors
            ├───────────────────────────┤
            │  Buffer Pool / Pager      │  caches fixed-size pages in memory
            ├───────────────────────────┤
            │  Disk / OS File I/O       │  one database file (+ WAL later)
            └───────────────────────────┘
```

## Roadmap

Each phase is a self-contained milestone. Check items off as they're finished, and write down what you learned in the [Learning Log](#learning-log).

### Phase 0: Skeleton
- [ ] Project layout (`src/`, `include/`, `tests/`) and a build script or Makefile
- [ ] A REPL loop that reads input and handles meta-commands (`.exit`, `.help`)
- [ ] Clear error handling for unrecognized input

### Phase 1: In-memory, single hard-coded table
- [ ] A fixed schema, for example `users(id INT, username VARCHAR(32), email VARCHAR(255))`
- [ ] `insert 1 alice alice@example.com` and `select`
- [ ] Row serialization: pack a struct into a compact byte layout and unpack it again
- [ ] Store rows in fixed-size pages held in memory

**Concepts:** row format, fixed-length records, pages

### Phase 2: Persistence
- [ ] A **pager** that reads and writes 4 KB pages at page-aligned offsets in a single file
- [ ] Flush to disk on `.exit`, reload on startup
- [ ] A **cursor** abstraction for walking the table

**Concepts:** page-oriented storage, the reason databases use fixed-size blocks

### Phase 3: B-tree storage
- [ ] Leaf node format (header, cells, key/value layout)
- [ ] Binary search inside a node
- [ ] Leaf splits, internal nodes, and splitting the root
- [ ] Rows come back sorted by primary key, and duplicate keys are rejected
- [ ] A `.btree` meta-command that prints the tree structure for debugging

**Concepts:** B+ trees, fanout, O(log n) lookups, node splitting

### Phase 4: A real (tiny) SQL front end
- [ ] A tokenizer for keywords, identifiers, literals, and symbols
- [ ] A recursive-descent parser that produces an AST
- [ ] `CREATE TABLE`, `INSERT INTO ... VALUES`, `SELECT cols FROM t WHERE ...`
- [ ] Error messages with the position of the problem

**Concepts:** lexing, parsing, grammars, ASTs

### Phase 5: Catalog and multiple tables
- [ ] A **system catalog**, a table that describes the other tables (like `sqlite_schema`)
- [ ] Multiple user-defined tables with column types `INT`, `TEXT`, `REAL`, and `BOOL`
- [ ] Variable-length records using a **slotted page** layout
- [ ] `UPDATE` and `DELETE`, with a free-page list so freed space gets reused

**Concepts:** metadata, slotted pages, fragmentation

### Phase 6: Query execution engine
- [ ] The **iterator (Volcano) model**: each operator has `open()`, `next()`, and `close()`
- [ ] Operators: SeqScan, Filter, Projection, Limit
- [ ] `ORDER BY` (in-memory sort first, then an external merge sort)
- [ ] Aggregates (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) and `GROUP BY`

**Concepts:** pipelined execution, operator trees

### Phase 7: Indexes and the buffer pool
- [ ] `CREATE INDEX` for secondary B-tree indexes
- [ ] An IndexScan operator
- [ ] A **buffer pool** with a fixed number of frames and an eviction policy (LRU, then Clock)
- [ ] Pin counts and dirty-page tracking
- [ ] Benchmarks of a sequential scan against an index scan, with the numbers recorded

**Concepts:** caching, eviction policies, choosing between an index and a full scan

### Phase 8: Joins
- [ ] Nested loop join
- [ ] Index nested loop join
- [ ] Hash join
- [ ] Sort-merge join
- [ ] Benchmarks of each join at different table sizes

**Concepts:** join algorithms and their trade-offs

### Phase 9: Query optimizer
- [ ] Rule-based rewrites (predicate pushdown, projection pushdown)
- [ ] Table statistics (row counts, distinct values) collected by an `ANALYZE` command
- [ ] Cost-based choice of access path and join order
- [ ] `EXPLAIN` to print the chosen plan

**Concepts:** cost models, cardinality estimation

### Phase 10: Transactions and recovery
- [ ] `BEGIN`, `COMMIT`, and `ROLLBACK`
- [ ] A **write-ahead log (WAL)** with log records and LSNs
- [ ] Crash recovery: replay the WAL on startup (a simplified version of ARIES)
- [ ] Checkpoints

**Concepts:** atomicity, durability, the ACID properties

### Phase 11: Concurrency
- [ ] Multiple clients (threads or a simple TCP server)
- [ ] Two-phase locking (2PL) and deadlock detection
- [ ] **MVCC**: versioned rows and snapshot isolation

**Concepts:** isolation levels, lock managers, multiversioning

### Stretch ideas
- `VACUUM` and compaction
- A column-oriented storage engine, compared against the row store
- LSM-tree storage, compared against the B-tree
- Hash indexes
- A network wire protocol and a client library
- Fuzzing the parser and the storage layer

## Project layout (planned)

```
personal_db/
├── include/        # header files (.h / .hpp)
├── src/
│   ├── main.cpp    # REPL entry point
│   ├── parser/     # tokenizer, parser, AST
│   ├── storage/    # pager, buffer pool, B-tree, page formats
│   ├── exec/       # executor and operators
│   └── catalog/    # schema and metadata
├── tests/          # unit tests and SQL script tests
├── docs/           # design notes and diagrams for each phase
└── README.md
```

## Building

C++17, standard library only. No external dependencies, apart from a test framework such as GoogleTest later on.

**MSVC (Developer Command Prompt):**
```bat
cl /std:c++17 /EHsc /W4 /Zi /Fe:personal_db.exe src\*.cpp
```

**GCC / Clang (MinGW, WSL, Linux, macOS):**
```sh
g++ -std=c++17 -Wall -Wextra -g -o personal_db src/*.cpp
```

Once there are subfolders in `src/`, switch to CMake.

Run it:
```sh
./personal_db mydata.db
```

## Example session (target for Phase 4)

```
db > CREATE TABLE users (id INT PRIMARY KEY, name TEXT, email TEXT);
db > INSERT INTO users VALUES (1, 'alice', 'alice@example.com');
db > INSERT INTO users VALUES (2, 'bob', 'bob@example.com');
db > SELECT name FROM users WHERE id = 2;
name
----
bob
(1 row)
db > .exit
```

## Testing

- **Unit tests** for each module: serialization, pager, B-tree insert, search, and split, and the tokenizer.
- **Integration tests** that pipe SQL scripts into the binary and compare the output with the expected output.
- **Persistence tests** that insert rows, exit, restart, and check the rows are still there.
- **Sanitizers** (`-fsanitize=address,undefined` with GCC/Clang) or Valgrind to catch memory bugs early.

## Design principles

1. **Make it work, then make it fast.** Write the simple version first and measure it before optimizing.
2. **One concept per phase.** Don't mix a new storage format with a new parser feature in the same phase.
3. **Write down the "why".** For each phase, add a short note in `docs/` covering the decision made, the alternatives, and the trade-offs.
4. **Control the bytes on disk.** Use C++ for abstractions like classes, RAII, and `std::variant`, but never write C++ objects to disk directly. Serialize every page and row explicitly into a byte buffer, so the file format is defined by the code and doesn't depend on the compiler.
5. **Make internals visible.** Meta-commands like `.btree`, `.pages`, and `EXPLAIN` turn hidden state into something you can see and learn from.

## Learning resources

- **"Let's Build a Simple Database"** by cstack, a step-by-step SQLite clone in C that translates easily to C++ (closest to Phases 0–3)
- **CMU 15-445/645 Intro to Database Systems** by Andy Pavlo, with free lectures on YouTube
- **_Database Internals_** by Alex Petrov, on storage engines and distributed systems
- **_Architecture of a Database System_** by Hellerstein, Stonebraker, and Hamilton, a free paper
- **SQLite documentation:** "Database File Format" and "Architecture of SQLite"
- **_Designing Data-Intensive Applications_** by Martin Kleppmann, for the bigger picture

## Learning log

Add one entry per milestone: what you built, what surprised you, and what you'd do differently.

| Date | Phase | Notes |
|------|-------|-------|
|      |       |       |
