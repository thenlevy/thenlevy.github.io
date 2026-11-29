---
date: "2026-10-31T23:55:00+01:00"
draft: false
aliases:
  - /posts/bonzai_1/
title: "`bonsai` Part I: How Postgres stores pages on disk"
description: "Finding the file behind a Postgres table, reading its first 8 KB page byte by byte, then fetching and parsing pages in Rust."
---

I have started [`bonsai`](https://github.com/thenlevy/bonsai): a small B-tree engine that mimics Postgres's on-disk format. My goal with this project is to understand the internals of some of Postgres's features (MVCC, crash recovery, etc.) by implementing them myself.
As I progress, I want to write posts about the concepts that I will learn along the way, and show how they translate into code.

In this article, we look at where Postgres stores a table on disk and how its pages are laid out, and we implement utilities to read and parse Postgres pages from the file system.
The rows stored inside these pages will be the subject of a later post.

# Looking at a table on disk

## Setting up a cluster

Before digging into code, let's start by inspecting files actually created by Postgres.
We start by creating a new _cluster_ (i.e. a collection of databases managed by a Postgres instance), and starting an instance to manage it.
Then we create the `bonsai` database and connect to it:

```sh
# Create a new cluster, with a checksum in every page
# (--data-checksums is the default only since Postgres 18)
initdb -D data --data-checksums -U postgres -A trust
# Start the postgres instance
pg_ctl -D data -l log start
# Create the database
createdb -U postgres bonsai
# Connect to the database with the psql client
psql -U postgres -d bonsai
```

Using the `psql` client, we create a table with a few rows, and we use the `CHECKPOINT` command to force the changes to be written to disk.
This is needed because, to save disk I/O, the `INSERT` only modifies Postgres's in-memory copy of the page.
In regular use, the page would be written to disk later; `CHECKPOINT` forces that to happen now.

```sql
CREATE TABLE t (id int8 GENERATED ALWAYS AS IDENTITY, payload text);
INSERT INTO t (payload) VALUES ('Hello, World!'), ('Bonjour Bonsai'), ('An other row');
CHECKPOINT;
```

Note that, despite keeping the modified data in memory, Postgres can still guarantee that committed data survives a crash.
We will see how when we explore the WAL.

## Finding the file holding our table's data

Everything a cluster stores lives under its `data` directory, and each database gets a subdirectory of `base/` named after the database's OID (Object IDentifier):

```text
bonsai=# SELECT oid, datname FROM pg_database;
  oid  |  datname
-------+-----------
     5 | postgres
 16384 | bonsai
     1 | template1
     4 | template0
(4 rows)
```

Each _relation_ (table, index, sequence, ...) of a database is associated with up to four _forks_:
the _main fork_, which contains the actual data stored in the relation, and optionally the _free space map fork_ (`fsm`), the _visibility map fork_ (`vm`), and the _init fork_.

We'll explore the `fsm` and `vm` forks when we discuss how `VACUUM` works.

Forks are named after the relation's `relfilenode`, which can be found in the `pg_class` catalog:

```text
bonsai=# SELECT oid, relname, relfilenode FROM pg_class WHERE relname = 't';
  oid  | relname | relfilenode
-------+---------+-------------
 16386 | t       |       16386
(1 row)
```

This tells us that the main fork of our table is called `16386`.

Forks larger than 1 GB are split into _segments_, each stored as a file of up to 1 GB.
The first segment is stored in a file whose name is exactly the name of the fork, and the names of subsequent segments are suffixed with `.{idx}` where `idx` starts at 1 for the 2nd segment: `16386`, `16386.1`, `16386.2`, ...
See [Database File Layout](https://www.postgresql.org/docs/current/storage-file-layout.html) in the Postgres documentation for the details.

{{< callout type="note" icon="🕳️" title="OID or relfilenode?" >}}
For now the table's `relfilenode` is equal to its OID, but the two diverge as soon as the table is rewritten (by a `TRUNCATE` or a `VACUUM FULL` for example): the new version of the table goes into a new file and the old file is deleted.
{{< /callout >}}

For now our table is small, so we expect its data to live in `data/base/16384/16386`.

We could also have reached this conclusion using the `pg_relation_filepath` function, which immediately gives us the result.

```text
bonsai=# SELECT pg_relation_filepath('t');
 pg_relation_filepath
----------------------
 base/16384/16386
(1 row)
```

Fork segments are sequences of blocks of `BLCKSZ` bytes, where `BLCKSZ` is a constant chosen when Postgres is compiled. In practice `BLCKSZ` is almost always 8192 bytes, and this is the value we'll use in `bonsai`.

Block `n` of a fork starts at position `n * BLCKSZ` bytes from the start of the fork (counting across its segments).

{{< callout type="note" icon="📄" title="Block or page?" >}}
Postgres tends to use the word _block_ when talking about a position in a file and _page_ when referring to its content, but the two words are often used interchangeably.
{{< /callout >}}

## The first page

Our table is small, so it has only one block. Its main fork is therefore stored in a single file that is 8192 bytes long:

```text
$ wc -c data/base/16384/16386
8192 data/base/16384/16386
```

Let's look at it:

```text
$ hexdump -C data/base/16384/16386
00000000  00 00 00 00 a8 42 b6 01  1b 34 00 00 24 00 70 1f  |.....B...4..$.p.|
00000010  00 20 04 20 00 00 00 00  d0 9f 5c 00 a0 9f 5e 00  |. . ......\...^.|
00000020  70 9f 5a 00 00 00 00 00  00 00 00 00 00 00 00 00  |p.Z.............|
00000030  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00001f70  e4 02 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00001f80  03 00 02 00 02 08 18 00  03 00 00 00 00 00 00 00  |................|
00001f90  1b 41 6e 20 6f 74 68 65  72 20 72 6f 77 00 00 00  |.An other row...|
00001fa0  e4 02 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00001fb0  02 00 02 00 02 08 18 00  02 00 00 00 00 00 00 00  |................|
00001fc0  1f 42 6f 6e 6a 6f 75 72  20 42 6f 6e 73 61 69 00  |.Bonjour Bonsai.|
00001fd0  e4 02 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00001fe0  01 00 02 00 02 08 18 00  01 00 00 00 00 00 00 00  |................|
00001ff0  1d 48 65 6c 6c 6f 2c 20  57 6f 72 6c 64 21 00 00  |.Hello, World!..|
00002000
```

Before we dive into the details of how to interpret those bytes, we can already notice that the file has the following structure:

- There are non-zero bytes at the very beginning of the file.
- Then a long empty region.
- Then a non-empty region, which notably contains the three strings that we inserted into the table, in reverse order of insertion.

# Anatomy of a page ([PR #1](https://github.com/thenlevy/bonsai/pull/1))

All pages share the same layout, described in [bufpage.h](https://github.com/postgres/postgres/blob/master/src/include/storage/bufpage.h) and summarized in the documentation of `bonsai`'s [`page` module](/bonsai/part-1/doc/bonsai/storage/page/index.html):

```text
+--------+---------------+----------------+--------------+---------+
| header | line pointers |→  free space  ←| tuple data   | special |
+--------+---------------+----------------+--------------+---------+
0        24          pd_lower         pd_upper     pd_special    8192
```

- A 24-byte **header**.
- An array of **line pointers** of 4 bytes each, one per tuple, which grows forward.
- The **tuples** (versions of rows), which are added from the end of the page and grow backward.
- The **free space** in between. The page is full when the two meet.
- At the very end, a **special space** reserved for the access method. B-tree indexes, for example, use it to embed their topology.
  Heap pages (pages that store the data) do not use it.

In our hexdump above, the "non-zero region at the beginning" corresponds to the header and the line pointers, and the "non-empty region at the end" corresponds to the tuples.

| Bytes            | Content                    |
| ---------------- | -------------------------- |
| `0x0000..0x0018` | the header                 |
| `0x0018..0x0024` | three line pointers        |
| `0x0024..0x1f70` | free space                 |
| `0x1f70..0x2000` | three tuples, newest first |

## The header

In `bonsai`, a [`Page`](/bonsai/part-1/doc/bonsai/storage/page/struct.Page.html) is nothing but its bytes, and its header is parsed into a [`Header`](/bonsai/part-1/doc/bonsai/storage/page/struct.Header.html) whose fields mirror Postgres's `PageHeaderData` (most doc comments are omitted in the excerpts of this post):

```rust
/// An 8 KB block, exactly as stored on disk.
pub struct Page {
    pub bytes: [u8; BLCKSZ],
}

pub struct Header {
    pub lsn: Option<XLogRecPtr>,
    pub checksum: u16,
    pub flags: PageFlags,
    pub lower: LocationIndex,
    pub upper: LocationIndex,
    pub special: LocationIndex,
    pub pagesize_version: u16,
    pub prune_xid: Option<TransactionId>,
}
```

Here is how these fields map to the first 24 bytes of our page:

| Offset | Size | Field                 | Bytes                     | Value            |
| -----: | ---: | --------------------- | ------------------------- | ---------------- |
|      0 |    8 | `pd_lsn`              | `00 00 00 00 a8 42 b6 01` | `0/1B642A8`      |
|      8 |    2 | `pd_checksum`         | `1b 34`                   | 13339            |
|     10 |    2 | `pd_flags`            | `00 00`                   | no flag set      |
|     12 |    2 | `pd_lower`            | `24 00`                   | 36               |
|     14 |    2 | `pd_upper`            | `70 1f`                   | 8048             |
|     16 |    2 | `pd_special`          | `00 20`                   | 8192             |
|     18 |    2 | `pd_pagesize_version` | `04 20`                   | 8196 = 8192 \| 4 |
|     20 |    4 | `pd_prune_xid`        | `00 00 00 00`             | none             |

In a few words:

- `pd_lsn` (_log sequence number_) is the position in the WAL just past the last record that modified the page. This is the heart of write-ahead logging: the buffer manager won't write the page to disk until the WAL has been flushed up to that point, and crash recovery uses it to skip the records the page already reflects.
- `pd_checksum` is a 16-bit checksum of the page's content and of its block number, set when the page is written to disk (see [Checksums](#checksums) below).
- `pd_flags` holds three hint bits: some line pointers are unused and can be reused (`PD_HAS_FREE_LINES`), a recent `UPDATE` found no room on the page (`PD_PAGE_FULL`), and every row on the page is visible to every transaction (`PD_ALL_VISIBLE`).
- `pd_lower`, `pd_upper` and `pd_special` are the boundaries of the diagram above: our three line pointers end at 24 + 3 × 4 = 36, our tuples start at 8048, and heap pages have no special space, so `pd_special` is the end of the page.
- `pd_pagesize_version` packs the page size and the version of the layout (4, since Postgres 8.3) into a single 16-bit integer: 8192 \| 4 = 8196.
- `pd_prune_xid` is the oldest transaction that deleted or updated a row on the page, a hint that pruning the page may free some space. Nothing was deleted yet, so it is zero.

The project's [rustdoc](/bonsai/part-1/doc/bonsai/storage/page/struct.Header.html) goes into more detail.

### Parsing the header

Fields are stored in the machine's byte order, and `bonsai` assumes little-endian (see `read_u16` below).
How the LSN is parsed is a bit convoluted for historical reasons:
The LSN used to be handled as two 32-bit integers, a "log file" number and an offset within that file, so that the WAL could grow past 4 GB using only 32-bit integers.
It has been a single 64-bit integer since Postgres 9.3, but pages still store the two halves so that the on-disk format did not change.

```rust
impl Header {
    /// Parses a header, with the checks Postgres runs before letting a page
    /// into the buffer pool. They don't prove the header right, only plausible.
    pub fn try_from_raw(raw: &[u8; HEADER_SIZE]) -> Result<Self, InvalidHeader> {
        // Postgres stores the LSN as two 32-bit halves, high half first.
        let lsn = (u64::from(read_u32(raw, 0)) << 32) | u64::from(read_u32(raw, 4));
        let header = Header {
            lsn: XLogRecPtr::from_raw(lsn),
            checksum: read_u16(raw, 8),
            flags: PageFlags::try_from(read_u16(raw, 10))?,
            lower: LocationIndex(read_u16(raw, 12)),
            upper: LocationIndex(read_u16(raw, 14)),
            special: LocationIndex(read_u16(raw, 16)),
            pagesize_version: read_u16(raw, 18),
            prune_xid: TransactionId::from_raw(read_u32(raw, 20)),
        };
        let Header { lower, upper, special, .. } = header;
        if !(lower <= upper
            && upper <= special
            && usize::from(special) <= BLCKSZ
            && usize::from(special) % MAXIMUM_ALIGNOF == 0)
        {
            return Err(InvalidHeader::Offsets { lower, upper, special });
        }
        Ok(header)
    }
}

fn read_u16(raw: &[u8], offset: usize) -> u16 {
    u16::from_le_bytes([raw[offset], raw[offset + 1]])
}
// fn read_u32 follows the same pattern
```

Postgres does not trust what it reads from disk.
Before letting a page into the buffer pool, [`PageIsVerified`](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/backend/storage/page/bufpage.c#L63-L174) checks that its header is plausible: no unknown bit is set in `pd_flags`, `pd_lower <= pd_upper <= pd_special <= BLCKSZ`, and `pd_special` is aligned.
`try_from_raw` runs the same checks, the one on flags being done by `PageFlags::try_from`, which refuses bits Postgres doesn't define.

Postgres uses the value 0 to mean "invalid" for both LSNs and transaction IDs.
In `bonsai`, these types wrap non-zero integers, so the invalid value becomes `None` and the `Option` is free:

```rust
pub struct XLogRecPtr(NonZeroU64);

impl XLogRecPtr {
    /// The LSN stored as `raw`, or `None` if `raw` is 0.
    pub fn from_raw(raw: u64) -> Option<Self> {
        NonZeroU64::new(raw).map(XLogRecPtr)
    }
}

const _: () = assert!(size_of::<Option<XLogRecPtr>>() == size_of::<u64>());
```

## Checksums

When the option is enabled (which is the case by default since Postgres 18), Postgres stores a 16-bit checksum in every page in order to detect data corruption.

A deep dive into the algorithm that computes the checksum would go beyond the scope of this series.
What really matters is that `bonsai` computes exactly the same value as Postgres, which the tests below check.
We therefore rely on an AI-generated translation of the C code in [checksum_impl.h](https://github.com/postgres/postgres/blob/master/src/include/storage/checksum_impl.h) to Rust.
Still, one property is worth pointing out: the checksum takes the block number into account, so a valid page written at the wrong place is caught (our page validates as block 0, but as block 1 the computed checksum would be 13340 instead of 13339).

```rust
/// The checksum `page` should carry when stored at `block`. The page's own
/// `pd_checksum` field is read as zero.
pub fn checksum_page(page: &Page, block: BlockNumber) -> u16 {
    // Mixing in the block number catches a valid page written to the wrong place.
    let checksum = checksum_block(page) ^ block.0;
    (checksum % 65535 + 1) as u16
}
```

{{< callout type="note" icon="🔍" title="Where is the checksum?" >}}
If you inspect the page with `pageinspect` right after the `CHECKPOINT`, you will find no checksum:

```text
bonsai=# SELECT lsn, checksum, lower, upper FROM page_header(get_raw_page('t', 0));
    lsn    | checksum | lower | upper
-----------+----------+-------+-------
 0/1B642A8 |        0 |    36 |  8048
(1 row)
```

`get_raw_page` reads the page through the buffer pool, and the copy of the page that lives there has never had a checksum.
When Postgres writes a page, it computes the checksum on a private copy of the page (other processes may be setting hint bits concurrently, which would invalidate it), writes that copy, and leaves the buffer untouched.

After restarting the server, the page is read back from disk, and the checksum shows up.
{{< /callout >}}

## Validated pages

The checks described so far are bundled in [`Page::try_validated_for_block`](/bonsai/part-1/doc/bonsai/storage/page/struct.Page.html#method.try_validated_for_block), the counterpart of Postgres's [`PageIsVerified`](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/backend/storage/page/bufpage.c#L63-L174).
It returns a `ValidatedPage`, a page whose checksum and header have been checked for a given block.
When Postgres extends a relation, it first writes pages of zeros to the file and initializes them in memory later, so a crash can leave all-zero pages behind. Such pages are therefore valid, even though they have no checksum.
A page whose `pd_upper` is 0 has never been initialized, and is accepted only if all its bytes are zero:

```rust
pub fn try_validated_for_block<'a>(
    &'a self,
    block: BlockNumber,
) -> Result<ValidatedPage<'a>, PageError> {
    if self.is_uninitialized() {
        return if self.iter().all(|&byte| byte == 0) {
            Ok(ValidatedPage { page: Cow::Borrowed(self), block })
        } else {
            Err(PageError::InvalidHeader { block })
        };
    }
    // Otherwise, the checksum must match and the header must be valid.
    // ...
}
```

On the write side, [`Page::try_set_checksum_for_block`](/bonsai/part-1/doc/bonsai/storage/page/struct.Page.html#method.try_set_checksum_for_block) refuses pages with an invalid header, stamps the checksum and returns a `ValidatedPage` too.

# Testing framework ([PR #1](https://github.com/thenlevy/bonsai/pull/1))

Let's test our implementation against Postgres: we should be able to read pages written by Postgres, parse their headers and check that their checksums match.

To that end, we create a small testing framework, made of three pieces:

- **a script**, `make-db.sh`, which builds a fresh cluster and runs the fixtures against it;
- **fixtures**, SQL scripts that set up some state in the cluster and record what Postgres says about it;
- **Rust tests**, which load the pages Postgres wrote along with what it said about them, and compare both to what `bonsai` reads.

## Building a cluster

The script [`tests/fixtures/make-db.sh`](https://github.com/thenlevy/bonsai/blob/e41e161d3f9617ac9da8c68c2bd6c8b20833edc9/tests/fixtures/make-db.sh) rebuilds a cluster from scratch in the git-ignored `postgres/` directory.
It then runs every `tests/fixtures/*.sql` script, storing Postgres's output in `postgres/<name>.facts`, and stops the server cleanly so that every page is on disk.

## Recording what Postgres sees

The first fixture, [`postgres-heap-page.sql`](https://github.com/thenlevy/bonsai/blob/e41e161d3f9617ac9da8c68c2bd6c8b20833edc9/tests/fixtures/postgres-heap-page.sql), creates the same table as our walkthrough, and dumps the header of its first page with `pageinspect`:

```sql
CREATE TABLE t (id int8 GENERATED ALWAYS AS IDENTITY, payload text);
INSERT INTO t (payload) VALUES ('Hello, World!'), ('Bonjour Bonsai'), ('An other row');

-- Set the hint bits on the rows before the page is written.
SELECT count(*) FROM t \gset

-- Commit the fork state to disk, which sets the checksum on the page.
CHECKPOINT;

-- Dump the page's header in human readable format.
CREATE EXTENSION pageinspect;
SELECT pg_relation_filepath('t') AS path,
    lsn - '0/0' AS lsn,
    checksum::int & 65535 AS checksum,
    flags,
    lower,
    upper,
    special,
    pagesize | version AS pagesize_version,
    prune_xid
FROM page_header(pg_read_binary_file(pg_relation_filepath('t'), 0, 8192));
```

A few things in there deserve an explanation:

- The page is read with `pg_read_binary_file`, straight from the file, because the copy of the page in the buffer pool has no checksum.
- `lsn - '0/0'` turns the LSN into a plain number, and `checksum::int & 65535` turns the checksum, which `page_header` returns as a signed 16-bit integer, back into an unsigned one.
- Unlike our walkthrough, the fixture reads the table before the `CHECKPOINT`.

{{< callout type="note" icon="✍️" title="Reads that write" >}}
When a row is inserted, its header records the ID of the transaction that inserted it, but not whether that transaction committed.
The first query that reads the row after the commit looks the transaction's status up in the commit log (`pg_xact`), and caches the answer in the row's header as a _hint bit_, so that later readers don't have to.

Setting a hint bit modifies the page.
Without the `SELECT count(*)`, the first query to read `t` after the dump (for instance while looking around the cluster) would set the hint bits, the page would be written again with a new LSN and checksum, and the file would no longer match the saved facts.
In our walkthrough, which had no such `SELECT`, the two bytes `02 08` in each tuple header become `02 09` once a query has read the row.
{{< /callout >}}

`psql` is run in a mode that prints one `name=value` line per column, so the resulting `postgres-heap-page.facts` looks like this:

```text
path=base/5/16385
lsn=24527312
checksum=5983
flags=0
lower=36
upper=8048
special=8192
pagesize_version=8196
prune_xid=0
```

These values differ from our walkthrough because the fixture runs in another cluster, in its `postgres` database (OID 5).
Since it creates no database first, the identity sequence takes OID 16384 and the table 16385, and the LSN and the checksum differ too.

## Comparing with `bonsai`

On the Rust side, [`tests/postgres.rs`](https://github.com/thenlevy/bonsai/blob/e41e161d3f9617ac9da8c68c2bd6c8b20833edc9/tests/postgres.rs) reads the facts, loads block 0 of the file they point to into `POSTGRES.page`, and builds the header `pageinspect` saw into `POSTGRES.header`.

The tests check that `bonsai` reads the same header as `pageinspect`, that it computes the same checksum as Postgres, and that the page fails validation as block 1.
The most interesting one clears the checksum, seals the page again, and checks that `bonsai` writes back exactly the bytes Postgres wrote:

```rust
#[test]
fn sealing_writes_back_what_postgres_wrote() {
    let mut page = POSTGRES.page.clone();
    let mut header = page.header().unwrap();
    header.checksum = 0;
    page.set_header(header);
    let sealed = page.try_set_checksum_for_block(BlockNumber(0)).unwrap();
    assert_eq!(sealed.block(), BlockNumber(0));
    assert_eq!(sealed.page(), &POSTGRES.page);
}
```

# Reading blocks from a fork ([PR #2](https://github.com/thenlevy/bonsai/pull/2))

In the tests above, the page is read from the file system directly.
In Postgres, fetching pages from the file system is the job of the _storage manager_ ([`smgr.c`](https://github.com/postgres/postgres/blob/master/src/backend/storage/smgr/smgr.c) and [`md.c`](https://github.com/postgres/postgres/blob/master/src/backend/storage/smgr/md.c)).

In `bonsai`, this is done by the [`StorageManager`](/bonsai/part-1/doc/bonsai/storage/manager/struct.StorageManager.html).

A block is addressed by its relation, its fork and its block number:

```rust
pub struct RelFileNumber(pub u32);

pub enum ForkKind {
    Main = 0,
    FreeSpaceMap = 1,
    VisibilityMap = 2,
    Init = 3,
}

pub struct ForkIdentifier {
    pub rel: RelFileNumber,
    pub kind: ForkKind,
}

pub struct BlockIdentifier {
    pub fork: ForkIdentifier,
    pub block_number: BlockNumber,
}
```

A `StorageManager` is opened on the directory of a database (`base/<database OID>`), and turns these addresses into a file and an offset, following the naming rules we saw above.

To know how many blocks a fork has, `bonsai` follows the rules of Postgres's [`mdnblocks`](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/backend/storage/smgr/md.c#L1224-L1285):

- Segments are opened in order, until one is missing or isn't full: only the last segment of a fork can be partly filled.
- A partly written block at the end of a segment, left by a crash, doesn't count.
- A segment holding more than 1 GB of blocks is an error.

See [`load_fork`](https://github.com/thenlevy/bonsai/blob/1c543bb6beeb1c82a296bfe8c3fa7f712f560db1/src/storage/manager.rs#L139-L205) for the implementation.
The segments of a fork are opened and counted once, then cached, and [`read`](/bonsai/part-1/doc/bonsai/storage/manager/struct.StorageManager.html#method.read) checks that a block exists before reading it at its offset.

# Putting it all together

We can now fetch and validate the pages of our table in a few lines:

```rust
let smgr = StorageManager::open("data/base/16384").unwrap();
let block = BlockIdentifier {
    fork: ForkIdentifier {
        rel: RelFileNumber(16386),
        kind: ForkKind::Main,
    },
    block_number: BlockNumber(0),
};
let mut page = Page { bytes: [0; BLCKSZ] };
smgr.read(block, &mut page).unwrap();
let validated = page.try_validated_for_block(block.block_number).unwrap();
```

[`tests/storage_manager.rs`](https://github.com/thenlevy/bonsai/blob/1c543bb6beeb1c82a296bfe8c3fa7f712f560db1/tests/storage_manager.rs) runs this on the cluster built by `make-db.sh`: every block of every fork in its `postgres` database reads back identical to the file and validates, and reading one block past the end fails.

# What's next

We can now read any block of a fork and tell whether Postgres would accept it, but we do not know how to interpret the bytes past the header.
In the next post, we will look at line pointers and tuples, and learn how to recover the rows stored in the page.
