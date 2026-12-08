# sqlean.py

This package provides an SQLite Python wrapper bundled with [sqlean](https://github.com/nalgeon/sqlean) extensions. It's a drop-in replacement for the standard library's [sqlite3](https://docs.python.org/3/library/sqlite3.html) module.

```text
pip install sqlean.py
```

```python
import sqlean

# enable all extensions
sqlean.extensions.enable_all()

# has the same API as the default sqlite3 module
conn = sqlean.connect(":memory:")
conn.execute("create table employees(id, name)")

# and comes with sqlean extensions
cur = conn.execute("select stats_median(value) from stats_seq(1, 99)")
print(cur.fetchone())
# (50.0,)

conn.close()
```

## Features

`sqlean.py` adds extensions from the Sqlean project:

- [crypto](https://github.com/nalgeon/sqlean/blob/main/docs/crypto.md): Hashing, encoding and decoding data
- [define](https://github.com/nalgeon/sqlean/blob/main/docs/define.md): User-defined functions and dynamic SQL
- [fileio](https://github.com/nalgeon/sqlean/blob/main/docs/fileio.md): Reading and writing files
- [fuzzy](https://github.com/nalgeon/sqlean/blob/main/docs/fuzzy.md): Fuzzy string matching and phonetics
- [ipaddr](https://github.com/nalgeon/sqlean/blob/main/docs/ipaddr.md): IP address manipulation
- [math](https://github.com/nalgeon/sqlean/blob/main/docs/math.md): Math functions
- [regexp](https://github.com/nalgeon/sqlean/blob/main/docs/regexp.md): Regular expressions
- [stats](https://github.com/nalgeon/sqlean/blob/main/docs/stats.md): Math statistics
- [text](https://github.com/nalgeon/sqlean/blob/main/docs/text.md): String functions
- [time](https://github.com/nalgeon/sqlean/blob/main/docs/time.md): High-precision date/time
- [uuid](https://github.com/nalgeon/sqlean/blob/main/docs/uuid.md): Universally Unique IDentifiers
- [vsv](https://github.com/nalgeon/sqlean/blob/main/docs/vsv.md): CSV files as virtual tables

It also comes with SQLite's own extensions (always enabled):

- [dbpage](https://sqlite.org/dbpage.html): Raw access to database pages
- [dbstat](https://sqlite.org/dbstat.html): Disk usage statistics for tables and indexes
- [fts4](https://sqlite.org/fts3.html): Full-text search (legacy)
- [fts5](https://sqlite.org/fts5.html): Full-text search
- [geopoly](https://sqlite.org/geopoly.html): Polygon geometry functions
- [json](https://sqlite.org/json1.html): JSON functions
- [math](https://sqlite.org/lang_mathfunc.html): Built-in math functions
- [rtree](https://sqlite.org/rtree.html): R\*Tree spatial index
- [stmt](https://sqlite.org/stmt.html): Prepared statements as a virtual table

And is built with these SQLite options:

- [ENABLE_STAT4](https://sqlite.org/compile.html#enable_stat4): Better query plans using index statistics from `ANALYZE`
- [ENABLE_EXPLAIN_COMMENTS](https://sqlite.org/compile.html#enable_explain_comments): Comments in `EXPLAIN` output
- [LIKE_DOESNT_MATCH_BLOBS](https://sqlite.org/compile.html#like_doesnt_match_blobs): `LIKE` and `GLOB` never match BLOB values
- [MAX_VARIABLE_NUMBER](https://sqlite.org/limits.html#max_variable_number): Up to 250,000 parameters per query
- [MAX_MMAP_SIZE](https://sqlite.org/compile.html#max_mmap_size): Memory-mapped I/O up to 1 TB
- [USE_URI](https://sqlite.org/uri.html): URI filenames enabled by default

## Installation

```text
pip install sqlean.py
```

Note that the package name is `sqlean.py`, while the code imports are just `sqlean`. The `sqlean` package name was taken by some zomby project and the author seemed to be unavailable, so I had to add the `.py` suffix.

A binary package (wheel) is available for Python 3.10+ on the following operating systems:

- Linux (x86_64/aarch64, glibc and musl)
- macOS (x86_64/arm64)
- Windows (x86_64)

## Usage

All extensions are disabled by default. You can still use `sqlean` as a drop-in replacement for `sqlite3`:

```python
import sqlean as sqlite3

conn = sqlite3.connect(":memory:")
cur = conn.execute("select 'sql is awesome'")
print(cur.fetchone())
conn.close()
```

To enable all extensions, call `sqlean.extensions.enable_all()` before calling `connect()`:

```python
import sqlean

sqlean.extensions.enable_all()

conn = sqlean.connect(":memory:")
cur = conn.execute("select stats_median(value) from stats_seq(1, 99)")
print(cur.fetchone())
conn.close()
```

To enable specific extensions, call `sqlean.extensions.enable()`:

```python
import sqlean

sqlean.extensions.enable("stats", "text")

conn = sqlean.connect(":memory:")
cur = conn.execute("select stats_median(value) from stats_seq(1, 99)")
print(cur.fetchone())
conn.close()
```

## Building from source

Prepare source files:

```text
make prepare-src
make download-sqlite
make download-sqlean
```

Build and test the package:

```text
make clean build
```

## Credits

Based on the [pysqlite3](https://github.com/coleifer/pysqlite3) project. Available under the [Zlib license](LICENSE).
