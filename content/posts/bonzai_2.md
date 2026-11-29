---
date: "2026-11-22T11:50:00+01:00"
draft: true
title: "`bonzai` Part II: How Postgres stores rows in a page"
description: "Decoding line pointers, tuple headers and column values byte by byte, then scanning a Postgres table from its files in Rust."
---

In [the previous post]({{< relref "/posts/bonzai_1" >}}), we looked at how Postgres divides a table's data into pages, and where to fetch a page from the disk. We also looked at a page's structure and implemented a parser for a page's header.

In this post, we look at the rest of the page to understand the details of how rows are stored.

# Rows and tuples

Postgres features a _lock-free_ concurrency mechanism: It allows concurrent queries to read and write to the same table without waiting for each other, and it does so while also guaranteeing that a given transaction never sees an update made by another, non-committed transaction.
It achives this by using a concurrency method called _MVCC_ (for [multiversion concurrency control](https://www.postgresql.org/docs/current/mvcc-intro.html)): several versions of the same row coexist, and a given transaction only sees the versions that were committed before it started.

We will dive into the details of how MVCC works in future posts. For now, we only need to understand that what is stored in a page are _row versions_, also called _tuples_.

It does so by never changing a row in place: an `UPDATE` writes a new version of the row next to the old one, and a `DELETE` only marks the current version as deleted.
Each query then sees the table as it was when the query started, and ignores the versions written since.
This is _MVCC_, for [multiversion concurrency control](https://www.postgresql.org/docs/current/mvcc-intro.html).

MVCC is why we need two words where one seemed to be enough.
A _row_ is what a query returns.
A _tuple_ is one stored version of a row, at a fixed place in a page.
Old versions stay in the page until they are cleaned up, so a page can hold more tuples than the table has rows.

In this post, every table is filled by inserts that committed and is never modified afterwards, so each tuple is exactly one row.
Telling the tuples that are still rows from the others is the job of the next post.

A note on vocabulary: Postgres's source code says "tuple" or "heap tuple", and its documentation often says "row version".
The pages that hold the tuples of a table are called its _heap_.

# A page at a glance

The previous post gave [the layout of a page]({{< relref "/posts/bonzai_1#anatomy-of-a-page-pr-1" >}}): a header, an array of line pointers that grows forward, and tuples that are added from the end of the page.
Postgres designates a tuple by its _TID_ (tuple identifier), a pair of numbers such as `(0,2)`: a block number, then the number of a line pointer in the page of that block, counting from 1.
Here is where the TID `(0,2)` leads in the only page of our table `t`, which has three line pointers (`lp`) and three tuples:

```text
                    TID (0,2): block number 0, line pointer number 2
                    |
                    v
+--------+------+------+------+------------+---------+---------+---------+
| header | lp 1 | lp 2 | lp 3 | free space | tuple 3 | tuple 2 | tuple 1 |
+--------+------+------+------+------------+---------+---------+---------+
                    |                                ^
                    +-------- lp_off, lp_len --------+

                                  +--------------+-------------+---------+
                         tuple 2: | tuple header | null bitmap | columns |
                                  +--------------+-------------+---------+
```

A page is read in three steps, which are the next three sections of this post:

1. [**Line pointers**](#line-pointers-and-tids-pr-3) say where the tuples are: each one gives the position and the length of one tuple. A TID leads to a line pointer, and never directly to the bytes of the tuple.
2. [**A tuple**](#anatomy-of-a-tuple-pr-3) starts with a header, which records the transaction that inserted the tuple, the one that deleted it if there is one, and the number of columns. A bitmap that says which columns are NULL follows when it is needed.
3. [**The columns**](#from-a-tuple-to-a-row-pr-3) come last: their values are stored one after the other, and nothing in the tuple gives their names or their types.

[Scanning a table](#scanning-a-table-pr-3) is then a loop over the pages of the table, and over the line pointers of each page.

# Line pointers and TIDs ([PR #3](https://github.com/thenlevy/bonzai/pull/3))

## The line pointer array

Let's go back to the page of the table `t` of our walkthrough, whose hexdump started like this:

```text
00000000  00 00 00 00 a8 42 b6 01  1b 34 00 00 24 00 70 1f  |.....B...4..$.p.|
00000010  00 20 04 20 00 00 00 00  d0 9f 5c 00 a0 9f 5e 00  |. . ......\...^.|
00000020  70 9f 5a 00 00 00 00 00  00 00 00 00 00 00 00 00  |p.Z.............|
```

After the 24-byte header come the 12 bytes that we called "three line pointers": `d0 9f 5c 00`, `a0 9f 5e 00` and `70 9f 5a 00`.
Postgres can decode them for us, with the `heap_page_items` function of the [`pageinspect`](https://www.postgresql.org/docs/current/pageinspect.html) extension (installed with `CREATE EXTENSION pageinspect;`):

```text
bonzai=# SELECT lp, lp_off, lp_flags, lp_len FROM heap_page_items(get_raw_page('t', 0));
 lp | lp_off | lp_flags | lp_len
----+--------+----------+--------
  1 |   8144 |        1 |     46
  2 |   8096 |        1 |     47
  3 |   8048 |        1 |     45
(3 rows)
```

A line pointer is a 32-bit integer that packs three fields, declared as C bit fields in [itemid.h](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/include/storage/itemid.h#L25-L30):

```c
typedef struct ItemIdData
{
	unsigned	lp_off:15,		/* offset to tuple (from start of page) */
				lp_flags:2,		/* state of line pointer, see below */
				lp_len:15;		/* byte length of tuple */
} ItemIdData;
```

C leaves the order of bit fields to the compiler, and on a little-endian machine, GCC and Clang fill the integer from its lowest bit: `lp_off` ends up in the low 15 bits.
Read as a little-endian integer, our first line pointer `d0 9f 5c 00` is `0x005c9fd0`:

```text
 lp_len (15 bits)   lp_flags (2 bits)   lp_off (15 bits)
 000000000101110           01           001111111010000
       = 46               = 1               = 8144
```

The three of them decode to what `pageinspect` printed:

| Line pointer | Bytes         | As an integer | `lp_off`        | `lp_flags` | `lp_len` |
| -----------: | ------------- | ------------- | --------------- | ---------: | -------: |
|            1 | `d0 9f 5c 00` | `0x005c9fd0`  | 8144 (`0x1fd0`) |          1 |       46 |
|            2 | `a0 9f 5e 00` | `0x005e9fa0`  | 8096 (`0x1fa0`) |          1 |       47 |
|            3 | `70 9f 5a 00` | `0x005a9f70`  | 8048 (`0x1f70`) |          1 |       45 |

In a few words:

- `lp_off` is the position of the tuple, in bytes from the start of the page, like `pd_lower` and `pd_upper`.
- `lp_len` is the length of the tuple, in bytes.
- `lp_flags` is the state of the line pointer. 1 means that it points to a tuple, and we will meet the other states [below](#the-four-states-of-a-line-pointer).

These numbers fit with the header we decoded in the previous post: the three line pointers end at 24 + 3 × 4 = 36, which is `pd_lower`, and the lowest `lp_off`, 8048, is `pd_upper`.

Tuples are added from the end of the page, and [each one is given a multiple of 8 bytes](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/backend/storage/page/bufpage.c#L326-L328), so that it starts at an aligned position.
The first tuple is 46 bytes long, which is rounded up to 48: it starts at 8192 − 48 = 8144.
The next two start at 8144 − 48 = 8096 and 8096 − 48 = 8048.
The zero bytes that follow each tuple in the hexdump are this rounding, and `lp_len` does not count them.

We can now explain why a page fills from both ends.
Line pointers all have the same size and are found by their position, so they form an array that grows forward.
Tuples have varying sizes, so they are stacked from the other end.
The free space stays in one piece between the two, whatever the number and the sizes of the tuples.

Finally, 15 bits can address any byte of a page of up to 32 KB, and this is why `BLCKSZ` cannot be larger.

## TIDs

Every table has a hidden column named `ctid`, one of its [system columns](https://www.postgresql.org/docs/current/ddl-system-columns.html), which a query only gets when it asks for it by name:

```text
bonzai=# SELECT ctid, * FROM t;
 ctid  | id |    payload
-------+----+----------------
 (0,1) |  1 | Hello, World!
 (0,2) |  2 | Bonjour Bonsai
 (0,3) |  3 | An other row
(3 rows)
```

A `ctid` is a TID: the address of a tuple.
It is made of a block number and a _line pointer number_: the position of a line pointer in the array of that block's page, counting from 1.
This is the number that `heap_page_items` printed in its `lp` column.
Postgres does not read the `ctid` column from the file: it [fills it in](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/backend/access/common/heaptuple.c#L632-L674) with the place where it found the tuple.
With a TID, Postgres does not have to search the table for a tuple:

```text
bonzai=# SELECT * FROM t WHERE ctid = '(0,2)';
 id |    payload
----+----------------
  2 | Bonjour Bonsai
(1 row)
```

```text
TID (0,2)
 ├─ block number 0 ........... the page
 └─ line pointer number 2 .... its second line pointer: lp_off 8096, lp_len 47
                                └─ bytes 8096..8143 of the page: the tuple
```

A TID holds no position in bytes: it selects a line pointer, and the line pointer gives the bytes.
This indirection lets Postgres [move tuples inside a page](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/include/storage/bufpage.h#L63-L69) without changing their addresses.
For instance, when Postgres removes old tuples from a page, [`PageRepairFragmentation`](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/backend/storage/page/bufpage.c#L693-L824) packs the remaining ones together at the end of the page: their line pointers get a new `lp_off`, but keep their position in the array.

This matters because TIDs are stored outside of the page they point into.
Their main holders are indexes: an index entry maps a key to the TID of a tuple, and compacting a page would otherwise mean fixing every index of the table.
In other words, a TID names a line pointer, and the line pointer says where that name leads today.

{{< callout type="note" icon="🪪" title="Is ctid a row ID?" >}}
No: a `ctid` identifies a tuple, not a row.
An `UPDATE` writes a new tuple, so the row gets a new `ctid` (we will see it happen at [the end of this post](#whats-next)), and a `VACUUM FULL` rewrites the whole table.
{{< /callout >}}

## The four states of a line pointer

`lp_flags` can take four values, which read as the life of an address:

| `lp_flags` | Name          | What following the TID gives                                                                             |
| ---------: | ------------- | -------------------------------------------------------------------------------------------------------- |
|          1 | `LP_NORMAL`   | A tuple: `lp_len` bytes at `lp_off`                                                                      |
|          2 | `LP_REDIRECT` | Another line pointer of the same page, whose number is stored in `lp_off`                                |
|          3 | `LP_DEAD`     | Nothing: the tuple is gone, but indexes may still hold the TID, so the line pointer cannot be reused yet |
|          0 | `LP_UNUSED`   | Nothing: nobody holds the TID any more, and the next insert can reuse the line pointer                   |

Only `LP_NORMAL` appears in this post.
The other three show up once rows have been updated or deleted and Postgres has cleaned the page, which we will study in later posts.

Note that these states do not say whether a query can see a row: that is decided from the header of the tuple.
Every tuple that some transaction may still need has a normal line pointer.

## Line pointers in `bonzai`

In `bonzai`, all of this lives in the [`item` module](/bonzai/part-2/doc/bonsai/storage/item/index.html) (most doc comments are omitted in the excerpts of this post).
A [`LinePointer`](/bonzai/part-2/doc/bonsai/storage/item/enum.LinePointer.html) has one variant per state, which carries only the fields that mean something in that state, and every 32-bit integer decodes to one of them:

```rust
/// Position of a line pointer in a page's array, counting from 1.
pub struct LinePointerNumber(pub NonZeroU16);

pub enum LinePointer {
    Unused,
    Normal { offset: PageOffset, len: u16 },
    Redirect(Option<LinePointerNumber>),
    Dead { offset: PageOffset, len: u16 },
}

impl From<u32> for LinePointer {
    fn from(raw: u32) -> Self {
        // Postgres's `ItemIdData` packs the following into 32 bits, from the lowest bits up:
        // - `lp_off` (15 bits): a byte offset into the page, except in a redirect, where it is a
        //   line pointer number
        // - a state (2 bits)
        // - a length (15 bits)
        let lp_off = (raw & 0b_0111_1111_1111_1111) as u16;
        let len = (raw >> 17) as u16;
        match (raw >> 15) & 0b_11 {
            0b_00 => LinePointer::Unused,
            0b_01 => LinePointer::Normal {
                offset: PageOffset(lp_off),
                len,
            },
            0b_10 => LinePointer::Redirect(NonZeroU16::new(lp_off).map(LinePointerNumber)),
            0b_11 => LinePointer::Dead {
                offset: PageOffset(lp_off),
                len,
            },
            _ => unreachable!(),
        }
    }
}
```

Postgres's source calls a line pointer number an `OffsetNumber`, and reserves 0 as invalid (`InvalidOffsetNumber`), so a `LinePointerNumber` wraps a non-zero integer, like the LSNs and the transaction IDs of the previous post.
`PageOffset` is the new name of the previous post's `LocationIndex`: a number of bytes from the start of the page.

When a TID is stored on disk (in an index entry or, as we will see below, in the header of a tuple), it takes 6 bytes: the block number, as two 16-bit halves with the high half first, then the line pointer number.
Postgres [declares `ItemPointerData` this way](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/include/storage/itemptr.h#L20-L47) so that it needs only 2-byte alignment, and no padding:

```rust
pub struct Tid {
    pub block_number: BlockNumber,
    pub line_pointer_number: LinePointerNumber,
}

impl Tid {
    pub fn from_bytes(bytes: &[u8; TID_SIZE_BYTES]) -> Option<Self> {
        let half = |i: usize| u32::from(u16::from_le_bytes([bytes[i], bytes[i + 1]]));
        Some(Tid {
            block_number: BlockNumber((half(0) << 16) | half(2)),
            line_pointer_number: LinePointerNumber(NonZeroU16::new(u16::from_le_bytes([
                bytes[4], bytes[5],
            ]))?),
        })
    }
}
```

Finally, a page gives access to its line pointers with [`max_line_pointer_number`](/bonzai/part-2/doc/bonsai/storage/page/struct.Page.html#method.max_line_pointer_number) and [`line_pointer`](/bonzai/part-2/doc/bonsai/storage/page/struct.Page.html#method.line_pointer), the counterparts of Postgres's [`PageGetMaxOffsetNumber`](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/include/storage/bufpage.h#L387-L405) and [`PageGetItemId`](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/include/storage/bufpage.h#L264-L272): the array is made of the bytes between the header and `pd_lower`, and a page that was never initialized, which is all zeros, has none.
The counterpart of [`PageGetItem`](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/include/storage/bufpage.h#L370-L385) is [`item`](/bonzai/part-2/doc/bonsai/storage/page/struct.PageWithValidatedHeader.html#method.item), which returns the bytes that a normal line pointer designates, after checking that they lie between `pd_upper` and `pd_special`, where tuples live.
At this level, these bytes are only an [`Item`](/bonzai/part-2/doc/bonsai/storage/item/struct.Item.html): nothing here knows what a tuple is, and B-tree pages will store their index entries behind the same line pointers.

# Anatomy of a tuple ([PR #3](https://github.com/thenlevy/bonzai/pull/3))

## The header

The first line pointer of `t` says that a tuple occupies 46 bytes from offset 8144 (`0x1fd0`).
These are the last three lines of the hexdump of the previous post:

```text
00001fd0  e4 02 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00001fe0  01 00 02 00 02 08 18 00  01 00 00 00 00 00 00 00  |................|
00001ff0  1d 48 65 6c 6c 6f 2c 20  57 6f 72 6c 64 21 00 00  |.Hello, World!..|
```

A heap tuple starts with a header, described in [htup_details.h](https://github.com/postgres/postgres/blob/master/src/include/access/htup_details.h) and in the [Table Row Layout](https://www.postgresql.org/docs/current/storage-page-layout.html#STORAGE-TUPLE-LAYOUT) section of the documentation:

```text
+--------------------------+-------------+---------+----------------------+
| fixed header (23 bytes)  | null bitmap | padding | columns, each aligned |
+--------------------------+-------------+---------+----------------------+
0                          23                     t_hoff
```

Here is how the first 24 bytes of our tuple map to its fields (offsets are counted from the start of the tuple):

| Offset | Size | Field         | Bytes               | Value     |
| -----: | ---: | ------------- | ------------------- | --------- |
|      0 |    4 | `t_xmin`      | `e4 02 00 00`       | 740       |
|      4 |    4 | `t_xmax`      | `00 00 00 00`       | none      |
|      8 |    4 | `t_cid`       | `00 00 00 00`       | 0         |
|     12 |    6 | `t_ctid`      | `00 00 00 00 01 00` | `(0,1)`   |
|     18 |    2 | `t_infomask2` | `02 00`             | 2 columns |
|     20 |    2 | `t_infomask`  | `02 08`             | `0x0802`  |
|     22 |    1 | `t_hoff`      | `18`                | 24        |
|     23 |    1 | padding       | `00`                |           |

In a few words:

- `t_xmin` is the ID of the transaction that inserted the tuple, and `t_xmax` the ID of the one that deleted or locked it, 0 meaning that there is none. These two fields are what makes several versions of a row possible, and the next posts are about them.
- `t_cid` numbers, inside its transaction, the command that inserted or deleted the tuple.
- `t_ctid` is the TID of the tuple itself, or of its newer version once an `UPDATE` has written one. It links a version to the next one, and it is not where the `ctid` column comes from.
- `t_infomask2` holds the number of columns of the tuple in its low 11 bits, and three flags.
- `t_infomask` holds 16 flags, of which this post uses four (see below). `0x0802` is `HEAP_XMAX_INVALID | HEAP_HASVARWIDTH`.
- `t_hoff` is the size of the header, null bitmap included, rounded up to a multiple of 8: the columns start that many bytes into the tuple. Here, 23 becomes 24.

| Flag                  | Value    | Meaning                                                        |
| --------------------- | -------- | -------------------------------------------------------------- |
| `HEAP_HASNULL`        | `0x0001` | Some column is NULL, so a null bitmap follows the fixed header |
| `HEAP_HASVARWIDTH`    | `0x0002` | Some column has a variable length                              |
| `HEAP_XMIN_COMMITTED` | `0x0100` | Hint bit: the inserting transaction committed                  |
| `HEAP_XMAX_INVALID`   | `0x0800` | Hint bit: there is no deletion to take into account            |

Let's compare with what `pageinspect` reads (it calls `t_cid` `t_field3`, because these 4 bytes had another use for the `VACUUM FULL` of Postgres 8.4 and earlier):

```text
bonzai=# SELECT lp, t_xmin, t_xmax, t_field3, t_ctid, t_infomask2, t_infomask, t_hoff, t_bits
bonzai-# FROM heap_page_items(get_raw_page('t', 0));
 lp | t_xmin | t_xmax | t_field3 | t_ctid | t_infomask2 | t_infomask | t_hoff | t_bits
----+--------+--------+----------+--------+-------------+------------+--------+--------
  1 |    740 |      0 |        0 | (0,1)  |           2 |       2306 |     24 |
  2 |    740 |      0 |        0 | (0,2)  |           2 |       2306 |     24 |
  3 |    740 |      0 |        0 | (0,3)  |           2 |       2306 |     24 |
(3 rows)
```

Everything matches, except `t_infomask`: the file says `0x0802`, which is 2050, and `pageinspect` says 2306, which is `0x0902`.
The difference is `HEAP_XMIN_COMMITTED`, and nothing is wrong.
To answer the `SELECT ctid, * FROM t` of the previous section, Postgres had to find out whether transaction 740 had committed, and it cached the answer in the header of each tuple as a hint bit.
These are the "reads that write" of the previous post.
The bit was set in the copy of the page that lives in Postgres's memory, which is the one `get_raw_page` reads, and it will reach the file with the next checkpoint.

Keep these hint bits in mind: our scan will depend on them.

## Parsing the header

In `bonzai`, a [`Tuple`](/bonzai/part-2/doc/bonsai/heap/tuple/struct.Tuple.html) is made of a parsed [`TupleHeader`](/bonzai/part-2/doc/bonsai/heap/tuple/struct.TupleHeader.html) and of two slices of the page: the null bitmap, and the bytes of the columns.
The header keeps `t_infomask2` and `t_infomask` as stored, with one accessor per flag and one for the number of columns.
Their [documentation](/bonzai/part-2/doc/bonsai/heap/tuple/struct.TupleHeader.html#structfield.infomask2) shows where each of these twenty pieces sits and what it means, although most of them only matter in later posts.

A tuple is parsed from the item that its line pointer designates.
Once the fields of the fixed header are read, at the offsets of the table above, what remains is to find where the null bitmap ends and where the columns start:

```rust
impl<'a> Item<'a> {
    pub fn try_into_heap_tuple(self) -> Result<Tuple<'a>, TupleError> {
        // ...
        let bitmap_len = if header.has_null() {
            usize::from(header.natts()).div_ceil(8)
        } else {
            0
        };
        let header_size = usize::from(header.header_size);
        if header_size < FIXED_HEADER_SIZE_BYTES + bitmap_len
            || header_size % MAXIMUM_ALIGNOF_BYTES != 0
        {
            return Err(TupleError::BadHeaderSize {
                header_size: header.header_size,
            });
        }
        let columns_data = self.0.get(header_size..).ok_or(TupleError::Truncated)?;
        let bitmap = &self.0[FIXED_HEADER_SIZE_BYTES..FIXED_HEADER_SIZE_BYTES + bitmap_len];
        Ok(Tuple {
            header,
            null_bitmap: (bitmap_len > 0).then_some(bitmap),
            columns_data,
        })
    }
}
```

The null bitmap is only there when `HEAP_HASNULL` is set, with one bit per column, rounded up to whole bytes, and `t_hoff` (the `header_size` field) must leave room for it and be a multiple of 8.

A [`TupleError`](/bonzai/part-2/doc/bonsai/heap/tuple/enum.TupleError.html) describes a tuple that is invalid, with one exception: its variant `Unimplemented` is for tuples that Postgres reads without trouble, and that `bonzai` cannot read yet.
This is a rule for the whole series: when `bonzai` meets something that it cannot interpret yet, it fails instead of guessing.

# From a tuple to a row ([PR #3](https://github.com/thenlevy/bonzai/pull/3))

## What a tuple does not say

The header told us that our tuple has two columns, that they start at offset 24, and that at least one of them has a variable length.
That is all: nothing in a tuple says what the types of its columns are, or where each of them starts.
Postgres finds this in its catalog, where the [`pg_attribute`](https://www.postgresql.org/docs/current/catalog-pg-attribute.html) table records the type, the length and the alignment of every column of every table.

We created `t` ourselves as `(id int8, payload text)`, and this is enough to decode the remaining 22 bytes of the tuple:

| Offset | Size | Content                    | Bytes                                    | Value             |
| -----: | ---: | -------------------------- | ---------------------------------------- | ----------------- |
|     24 |    8 | `id`                       | `01 00 00 00 00 00 00 00`                | 1                 |
|     32 |    1 | length header of `payload` | `1d`                                     | 14 bytes in total |
|     33 |   13 | `payload`                  | `48 65 6c 6c 6f 2c 20 57 6f 72 6c 64 21` | Hello, World!     |

An `int8` is 8 bytes, in the byte order of the machine.
A `text` has no fixed length, so it starts with a length header.
Here, this header is the single byte `1d`: its lowest bit is set, which is the mark of a 1-byte header, and its other seven bits hold the length of the value, header included.
`0x1d >> 1` is 14, which leaves 13 bytes for `Hello, World!`, and brings us to offset 46: the end of the tuple, according to its line pointer.

`bonzai` has no catalog yet, so it knows a single table shape, hard-coded in its [`Row`](/bonzai/part-2/doc/bonsai/heap/tuple/deform/struct.Row.html) type:

```rust
pub struct Row {
    pub id: i64,
    pub payload: Option<String>,
    pub non_null_payload: String,
}
```

This is the shape of `t`, plus a third column: `non_null_payload text NOT NULL`.
The format has no need for it, but `(int8, text)` alone cannot show a NULL followed by another value, nor a variable-length value that starts wherever the previous one ends.
Note that `NOT NULL` is not stored in the tuple either: the constraint lives in the catalog and, in `bonzai`, in the type of the field.

## NULLs, short values and long values

Let's create a table that has this shape, with three rows chosen to show these cases:

```sql
CREATE TABLE t2 (
    id int8 GENERATED ALWAYS AS IDENTITY,
    payload text,
    non_null_payload text NOT NULL
);
INSERT INTO t2 (payload, non_null_payload) VALUES
    ('Hello, World!', 'short'),
    (NULL, 'after a NULL'),
    ('ab', repeat('x', 200));
CHECKPOINT;
```

Please resist the temptation to `SELECT` from `t2` for now: the reason is at [the end of this post](#putting-it-all-together).
`pageinspect` is safe, since it reads the raw page:

```text
bonzai=# SELECT pg_relation_filepath('t2');
 pg_relation_filepath
----------------------
 base/16384/16437
(1 row)

bonzai=# SELECT lp, lp_off, lp_flags, lp_len, t_ctid, t_infomask2, t_infomask, t_hoff, t_bits
bonzai-# FROM heap_page_items(get_raw_page('t2', 0));
 lp | lp_off | lp_flags | lp_len | t_ctid | t_infomask2 | t_infomask | t_hoff |  t_bits
----+--------+----------+--------+--------+-------------+------------+--------+----------
  1 |   8136 |        1 |     52 | (0,1)  |           3 |       2050 |     24 |
  2 |   8088 |        1 |     45 | (0,2)  |           3 |       2051 |     24 | 10100000
  3 |   7848 |        1 |    240 | (0,3)  |           3 |       2050 |     24 |
(3 rows)
```

```text
$ hexdump -C data/base/16384/16437
00000000  00 00 00 00 30 a0 be 01  e5 50 00 00 24 00 a8 1e  |....0....P..$...|
00000010  00 20 04 20 00 00 00 00  c8 9f 68 00 98 9f 5a 00  |. . ......h...Z.|
00000020  a8 9e e0 01 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000030  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00001ea0  00 00 00 00 00 00 00 00  e7 02 00 00 00 00 00 00  |................|
00001eb0  00 00 00 00 00 00 00 00  03 00 03 00 02 08 18 00  |................|
00001ec0  03 00 00 00 00 00 00 00  07 61 62 00 30 03 00 00  |.........ab.0...|
00001ed0  78 78 78 78 78 78 78 78  78 78 78 78 78 78 78 78  |xxxxxxxxxxxxxxxx|
*
00001f90  78 78 78 78 78 78 78 78  e7 02 00 00 00 00 00 00  |xxxxxxxx........|
00001fa0  00 00 00 00 00 00 00 00  02 00 03 00 03 08 18 05  |................|
00001fb0  02 00 00 00 00 00 00 00  1b 61 66 74 65 72 20 61  |.........after a|
00001fc0  20 4e 55 4c 4c 00 00 00  e7 02 00 00 00 00 00 00  | NULL...........|
00001fd0  00 00 00 00 00 00 00 00  01 00 03 00 02 08 18 00  |................|
00001fe0  01 00 00 00 00 00 00 00  1d 48 65 6c 6c 6f 2c 20  |.........Hello, |
00001ff0  57 6f 72 6c 64 21 0d 73  68 6f 72 74 00 00 00 00  |World!.short....|
00002000
```

Let's start with the second tuple, `(2, NULL, 'after a NULL')`, which starts at offset 8088 (`0x1f98`).
In the table below, "header" offsets are counted from the start of the tuple, and "data" offsets from the start of its columns, `t_hoff` bytes later:

| Where             | Bytes                                 | Meaning                                         |
| ----------------- | ------------------------------------- | ----------------------------------------------- |
| Header, offset 20 | `03 08`                               | `t_infomask` is `0x0803`: `HEAP_HASNULL` is set |
| Header, offset 22 | `18`                                  | `t_hoff` is still 24                            |
| Header, offset 23 | `05`                                  | The null bitmap: `0b0000_0101`                  |
| Data, offset 0    | `02 00 00 00 00 00 00 00`             | `id` = 2                                        |
| Data, offset 8    | `1b`                                  | 1-byte header: `0x1b >> 1` = 13 bytes in total  |
| Data, offset 9    | `61 66 74 65 72 20 61 20 4e 55 4c 4c` | after a NULL                                    |

- The _null bitmap_ has one bit per column, the first column in the lowest bit, and a bit set to 1 means that the column is **not** NULL. Here, columns 1 and 3 are present, and column 2 is NULL. `pageinspect` prints the lowest bit first, hence `10100000`.
- A NULL takes no bytes at all among the columns: the length header of `non_null_payload` directly follows `id`.
- `t_hoff` is still 24, because a bitmap for up to eight columns fits in byte 23, which was padding in the other tuples. A ninth column would push `t_hoff` to 32.

The first tuple, `(1, 'Hello, World!', 'short')`, has two short values side by side:

| Data offset | Bytes                     | Meaning                          |
| ----------: | ------------------------- | -------------------------------- |
|           0 | `01 00 00 00 00 00 00 00` | `id` = 1                         |
|           8 | `1d`                      | 1-byte header: 14 bytes in total |
|           9 | 13 bytes                  | Hello, World!                    |
|          22 | `0d`                      | 1-byte header: 6 bytes in total  |
|          23 | `73 68 6f 72 74`          | short                            |

The second length header is at offset 22, which is not a multiple of 4: a 1-byte header is not aligned.

The third tuple, `(3, 'ab', 'xxx…')`, has a value of 200 bytes, which is too long for a 1-byte header:

| Data offset | Bytes                     | Meaning                                          |
| ----------: | ------------------------- | ------------------------------------------------ |
|           0 | `03 00 00 00 00 00 00 00` | `id` = 3                                         |
|           8 | `07`                      | 1-byte header: 3 bytes in total                  |
|           9 | `61 62`                   | ab                                               |
|          11 | `00`                      | Padding                                          |
|          12 | `30 03 00 00`             | 4-byte header: `0x330 >> 2` = 204 bytes in total |
|          16 | 200 times `78`            | The 200 `x`                                      |

This time the header takes 4 bytes, and it is aligned: it starts at offset 12, after one byte of padding.

Postgres calls these variable-length values _varlena_, and the first byte of a varlena says which form its header takes.
On a little-endian machine (the [comment in varatt.h](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/include/varatt.h#L202-L226) also covers big-endian ones):

| First byte               | Form                                           | Length, header included                |
| ------------------------ | ---------------------------------------------- | -------------------------------------- |
| `xxxxxxx1`, except below | 1-byte header, for values of up to 126 bytes   | The byte, shifted right by 1           |
| `00000001`               | A pointer to a value stored outside of the row |                                        |
| `xxxxxx00`               | 4-byte header, for values of up to 1 GB        | The 32-bit integer, shifted right by 2 |
| `xxxxxx10`               | 4-byte header, followed by a compressed value  | The 32-bit integer, shifted right by 2 |

Postgres only compresses a value or moves it out of the row (this is [TOAST](https://www.postgresql.org/docs/current/storage-toast.html)) when the row exceeds about 2 KB.
Our rows stay far below, and `bonzai` refuses these two forms for now.

As for alignment: an `int8` starts at a multiple of 8, a 4-byte header starts at a multiple of 4, after zero bytes of padding, and a 1-byte header starts anywhere.
These offsets are counted from the start of the columns, but values end up aligned in the page as well, since `t_hoff` and the position of the tuple in the page are both multiples of 8.

This leaves one question: after `ab`, how does a reader know that it must skip a byte, when it cannot know yet which form of header comes next?
It looks at the next byte.
A 1-byte header is never zero, and padding is always zero.
So a non-zero byte means that the value starts right here, and a zero byte means that the value starts at the next multiple of 4 (if we already are on one, we are looking at a 4-byte header whose first byte is zero).
In Postgres, this is [`att_align_pointer`](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/include/access/tupmacs.h#L358-L377).

Note that the offset alone would not be enough to decide: at an offset that is not a multiple of 4, both forms are possible, and they call for opposite actions.
Our first and third tuples are exactly these two cases: `0d` at offset 22, read in place, and `00` at offset 11, skipped.

{{< callout type="note" icon="🔤" title="text or varchar?" >}}
Both are stored in exactly the same way.
`varchar(n)` only adds a length check when a value is written, and the limit is kept in the catalog, not in the page.
{{< /callout >}}

## Deforming a tuple

In Postgres, splitting a tuple into the values of its columns is called _deforming_ it: [`heap_deform_tuple`](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/backend/access/common/heaptuple.c#L1236-L1366) does it, and `heap_form_tuple` does the opposite.
`bonzai`'s [`deform`](/bonzai/part-2/doc/bonsai/heap/tuple/deform/fn.deform.html) reads the three columns of a `Row` one after the other, with a cursor that holds the index of the next column and the current offset in the bytes of the columns: [`Columns`](https://github.com/thenlevy/bonzai/blob/118d3014d07adb383bcdeaf745551ba642e58718/src/heap/tuple/deform.rs#L30-L164).
Its method `next_is_null` reads the null bitmap, and `next_varlena` applies the rules we have just seen:

```rust
impl<'t, 'a> Columns<'t, 'a> {
    /// Moves on to the next column and indicates whether it is NULL, or returns `None` if there are
    /// no more columns.
    fn next_is_null(&mut self) -> Option<bool> {
        if self.column >= self.tuple.header.natts() as usize {
            return None;
        }

        // One bit per column, lowest first. A set bit means the column is not NULL.
        let is_null = self
            .tuple
            .null_bitmap
            .is_some_and(|bitmap| bitmap[self.column / 8] & (1 << (self.column % 8)) == 0);
        self.column += 1;
        Some(is_null)
    }

    // ...

    fn next_varlena(&mut self) -> Result<Option<&[u8]>, TupleError> {
        if self.next_is_null().ok_or(TupleError::Truncated)? {
            return Ok(None);
        }

        // The header indicating the length may be 1 or 4 bytes long. This means that we need to
        // check the value of the current byte to determine whether we need to realign: We need to
        // realign if and only if the current byte is 0x00.
        self.offset = if *self
            .tuple
            .columns_data
            .get(self.offset)
            .ok_or(TupleError::Truncated)?
            == 0x00
        {
            self.offset.next_multiple_of(4)
        } else {
            self.offset
        };

        let first_byte = self
            .tuple
            .columns_data
            .get(self.offset)
            .ok_or(TupleError::Truncated)?;

        // See https://github.com/postgres/postgres/blob/master/src/include/varatt.h#L211-L223
        let (header_len, data_len) = match first_byte {
            0x01 => return Err(TupleError::Unimplemented(UnimplementedTuple::Toasted)),
            one_terminated @ x if x % 2 == 1 => (1, (one_terminated >> 1) as usize - 1),
            zero_terminated => {
                if zero_terminated & 0x02 == 0x02 {
                    return Err(TupleError::Unimplemented(UnimplementedTuple::Compressed));
                } else {
                    let bytes = self
                        .tuple
                        .columns_data
                        .get(self.offset..self.offset + 4)
                        .ok_or(TupleError::Truncated)?;
                    let word = u32::from_le_bytes(bytes.try_into().unwrap());
                    let len = ((word >> 2) as usize)
                        .checked_sub(4)
                        .ok_or(TupleError::Truncated)?;
                    (4, len)
                }
            }
        };
        self.offset += header_len;

        let data = self
            .tuple
            .columns_data
            .get(self.offset..self.offset + data_len)
            .ok_or(TupleError::Truncated)?;
        self.offset = self.offset + data_len;
        Ok(Some(data))
    }
}
```

The other methods are thin layers over these two.
`next_int8` aligns the offset to a multiple of 8 and reads 8 bytes, `next_text` checks that the bytes of a varlena are valid UTF-8, and the `_not_null` variants turn a NULL into an `UnexpectedNull` error.

A `text` can become a `String` because a Postgres database has a single encoding, and Postgres checks every value against it when the value comes in.
The database of our walkthrough is in UTF-8 (this is what `SHOW server_encoding` says), so a value that is not valid UTF-8 can only be a damaged or misread one.

As in the previous post, all of this assumes a little-endian machine, and this now includes the length headers: on a big-endian machine, their flag bits are at the other end of the first byte.

{{< callout type="note" icon="🔌" title="Can't a Postgres crate do this?" >}}
Client libraries such as `diesel` or `tokio-postgres` already turn bytes sent by Postgres into an `i64` or a `String`, but they decode another format: the one a running server produces for its clients.
On the wire, each value is preceded by a plain 32-bit length (-1 for a NULL), binary integers are big-endian, and there is no padding and no null bitmap.
The files hold the format that the server itself works on.
{{< /callout >}}

# Scanning a table ([PR #3](https://github.com/thenlevy/bonzai/pull/3))

## Getting pages through a buffer manager

At the end of the previous post, we asked the storage manager for a page, and validated it ourselves.
In Postgres, the code that reads tables never talks to the storage manager: it gets its pages from the _buffer manager_ ([`bufmgr.c`](https://github.com/postgres/postgres/blob/master/src/backend/storage/buffer/bufmgr.c)), which keeps recently used pages in memory, in the _buffer pool_.
`bonzai` now has the same layers:

```text
SeqScan ............... the heap access method   (heapam.c)
   │  validated_read(block) returns a PageGuard
BufferManager ......... the buffer manager       (bufmgr.c), which caches nothing yet
   │  read(block, &mut page)
StorageManager ........ the storage manager      (smgr.c, md.c)
   │
files ................. base/<database>/<relfilenode>
```

For now, our [`BufferManager`](/bonzai/part-2/doc/bonsai/storage/buffer/struct.BufferManager.html) has no pool: every call to [`validated_read`](/bonzai/part-2/doc/bonsai/storage/buffer/struct.BufferManager.html#method.validated_read) reads the block from disk into a fresh copy, validates it as in the previous post, and returns it inside a [`PageGuard`](/bonzai/part-2/doc/bonsai/storage/buffer/struct.PageGuard.html).
It already follows Postgres on two points:

- **Pages are validated here**, and not in the storage manager. In Postgres too, `md.c` returns the bytes as they are, and it is the buffer manager that runs [`PageIsVerified`](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/backend/storage/page/bufpage.c#L63-L174) on what it has read, because what to do with a bad page depends on who asked for it: one of its [reading modes](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/backend/storage/buffer/bufmgr.c#L886-L912) replaces a damaged page with an empty one.
- **A guard stands for a pin.** In Postgres, `ReadBuffer` returns a buffer that is _pinned_: a counter on the buffer says that someone is using it, so the pool will not give this buffer to another block until `ReleaseBuffer` drops the pin. A `PageGuard` owns a copy of its page for now, but it already borrows from the buffer manager. Once the pool exists, the page will live in memory owned by the manager, and the guard will pin it for as long as it lives.

The pool itself will get a post of its own.

## The sequential scan

A sequential scan reads the pages of a heap one after the other, and follows every line pointer of every page.
Our [`SeqScan`](/bonzai/part-2/doc/bonsai/heap/scan/struct.SeqScan.html) is an iterator that yields each row with its TID.
A table is designated by its `relfilenode`, as in the previous post, since names will only come with the catalog.

```rust
pub struct SeqScan<'a> {
    buffers: &'a BufferManager,
    fork: ForkIdentifier,
    block_count: BlockCount,
    /// The number of the next block to read.
    next_block_number: BlockNumber,
    /// The page being scanned, and the next line pointer to look at.
    current: Option<(PageGuard<'a>, LinePointerNumber)>,
    done: bool,
}

impl<'a> SeqScan<'a> {
    // ...

    fn next_row(&mut self) -> Result<Option<(Tid, Row)>, ScanError> {
        loop {
            let Some((page, next)) = &mut self.current else {
                if !self.block_count.contains(self.next_block_number) {
                    return Ok(None);
                }
                let block = BlockIdentifier {
                    fork: self.fork,
                    block_number: self.next_block_number,
                };
                let page = self
                    .buffers
                    .validated_read(block)
                    .map_err(ScanError::Read)?;
                self.current = Some((page, LinePointerNumber(NonZeroU16::MIN)));
                self.next_block_number.0 += 1;
                continue;
            };
            let block_number = page.block().block_number;
            let header_error = |error| ScanError::Header {
                block_number,
                error,
            };

            // We go to the next page if the current is empty (max_line_pointer_number is None) or
            // if we have read it entirely (next > max_line_pointer_number).
            let max_line_pointer_number = page.max_line_pointer_number().map_err(header_error)?;
            if max_line_pointer_number.is_none_or(|max| *next > max) {
                self.current = None;
                continue;
            }

            let tid = Tid {
                block_number,
                line_pointer_number: *next,
            };
            next.0 = next.0.saturating_add(1);
            let line_pointer = page
                .line_pointer(tid.line_pointer_number)
                .map_err(header_error)?;

            // A LinePointer::Redirect leads to a newer version in a HOT chain, which has a line
            // pointer of its own that the scan reaches anyway.
            let Some(LinePointer::Normal { offset, len }) = line_pointer else {
                continue;
            };
            let page = page.with_validated_header().map_err(header_error)?;
            let item = page
                .item(offset, len)
                .map_err(|error| ScanError::LinePointer { tid, error })?;

            let tuple_error = |error| ScanError::Tuple { tid, error };
            let tuple = item.try_into_heap_tuple().map_err(tuple_error)?;

            // For now we only support cases where all tuples are live rows:
            // * All transactions have been committed
            // * There was no deletion or replacement of the row by a newer version
            let header = tuple.header();
            if !(header.xmin_committed() && header.xmax_invalid()) {
                return Err(tuple_error(TupleError::Unimplemented(
                    UnimplementedTuple::UnsupportedVisibility {
                        infomask: header.infomask,
                    },
                )));
            }
            let row = deform(&tuple).map_err(tuple_error)?;
            return Ok(Some((tid, row)));
        }
    }
}
```

Here is how this compares with a sequential scan in Postgres:

- **The blocks are counted once**, when the scan starts (in `SeqScan::new`), and blocks added to the table afterwards are not read. Postgres [does the same](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/backend/access/heap/heapam.c#L366-L383): a scan must not return tuples that were inserted after it started anyway.
- **The scan holds a page and a line pointer number**, not a TID: it keeps its page pinned while it walks the line pointers, instead of fetching it again for each tuple. Postgres's scan state has [the same fields](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/include/access/heapam.h#L68-L73): `rs_cbuf` and `rs_cblock` for the page, `rs_coffset` for the line pointer number.
- **Pages of zeros are skipped.** Extending a table can leave such pages behind, as we saw in the previous post, and they have no line pointers.
- **Line pointers that are not normal are skipped**, as [in Postgres](https://github.com/postgres/postgres/blob/cab16d214bc5b70dd3514c5631ffa1f0acb3fed3/src/backend/access/heap/heapam.c#L1009-L1015): they hold no tuple.
- **Tuples that are not marked as live rows are refused.** This is where we part from Postgres, which decides whether a tuple is a row for the running query by looking at the transactions in `t_xmin` and `t_xmax`, and by asking its commit log whether they committed. `bonzai` does not read the commit log yet, but the hint bits cache its answers in the tuple. With both `HEAP_XMIN_COMMITTED` and `HEAP_XMAX_INVALID`, the tuple was inserted by a transaction that committed, and nothing deleted it: once no transaction is running, it is a row for everybody. Anything else makes the scan fail with `UnsupportedVisibility`.

The iterator stops after the first error, and a [`ScanError`](/bonzai/part-2/doc/bonsai/heap/scan/enum.ScanError.html) says where it happened: a block number, or a TID.

# Testing against Postgres ([PR #3](https://github.com/thenlevy/bonzai/pull/3))

The previous post set up a testing framework: `make-db.sh` builds a cluster and runs SQL fixtures in it, the fixtures record what Postgres says about the state they create, and Rust tests compare it with what `bonzai` reads in the files.

A new fixture, [`heap-scan.sql`](https://github.com/thenlevy/bonzai/blob/118d3014d07adb383bcdeaf745551ba642e58718/tests/fixtures/heap-scan.sql), creates a table that has the three columns of `Row`, and 1000 rows that fill 43 pages.
Their values make every case of the previous section happen: NULLs, empty strings, non-ASCII text, lengths on both sides of 126 bytes, with and without padding.
The table's primary key also makes Postgres build a B-tree on `id`, which we will read in a later post.
The fixture then records what Postgres sees:

```sql
-- Sets the hint bits, so that every row reads as committed without
-- Postgres's commit log.
SELECT count(*) FROM heap_scan \gset

-- ...

COPY (
    SELECT ctid, id, payload, non_null_payload FROM heap_scan ORDER BY ctid
) TO :'rows_file';

-- Every line pointer and tuple header, as pageinspect reads them.
CREATE EXTENSION IF NOT EXISTS pageinspect;
COPY (
    SELECT blkno, lp, lp_off, lp_flags, lp_len,
        t_xmin, t_xmax, t_field3, t_ctid, t_infomask2, t_infomask, t_hoff
    FROM generate_series(0, pg_relation_size('heap_scan') / 8192 - 1) AS blkno,
        heap_page_items(get_raw_page('heap_scan', blkno))
    ORDER BY blkno, lp
) TO :'items_file';
```

A few things in there deserve an explanation:

- The `SELECT count(*)` sets the hint bits before the pages are written, since our scan requires them.
- What Postgres sees goes to two files written by `COPY`: the rows with their `ctid`, as `SELECT` returns them, and every line pointer and tuple header, as `heap_page_items` returns them. `COPY` needs absolute paths, which the script builds from the `data_directory` setting and keeps in the `psql` variables `rows_file` and `items_file`.
- [`make-db.sh`](https://github.com/thenlevy/bonzai/blob/118d3014d07adb383bcdeaf745551ba642e58718/tests/fixtures/make-db.sh) now starts the server with `autovacuum = off`. A `VACUUM` running in the background could modify pages after the script has recorded them (it sets a flag in page headers and can freeze tuples, which changes LSNs and checksums), and the tests would then fail from time to time.

On the Rust side, [`tests/heap.rs`](https://github.com/thenlevy/bonzai/blob/118d3014d07adb383bcdeaf745551ba642e58718/tests/heap.rs) has two tests:

- `a_sequential_scan_returns_what_select_returned` checks that our scan returns exactly the rows that `SELECT` returned, each at the same TID. It first asserts that the fixture does contain each of the cases listed above, so that a later change to the fixture cannot silently remove one.
- `line_pointers_and_tuple_headers_read_like_pageinspect` compares every line pointer and every field of every tuple header of the 43 pages with what `pageinspect` read.

Cases that such a table cannot contain are covered by [unit tests](https://github.com/thenlevy/bonzai/blob/118d3014d07adb383bcdeaf745551ba642e58718/src/heap/scan.rs#L153-L384) on pages built by hand: line pointers that are unused, dead or redirected, a line pointer that points into the page header, tuples without the right hint bits, and a page stored at the wrong block.

# Putting it all together

We can now scan `t2`, the table of our walkthrough that has the shape of a `Row`:

```rust
let smgr = StorageManager::open("data/base/16384").unwrap();
let buffers = BufferManager::new(smgr);
for result in SeqScan::new(&buffers, RelFileNumber(16437)).unwrap() {
    match result {
        Ok((tid, row)) => println!("{tid} {row:?}"),
        Err(error) => println!("error: {error:?}"),
    }
}
```

The first run is a disappointment:

```text
error: Tuple { tid: Tid { block_number: BlockNumber(0), line_pointer_number: LinePointerNumber(1) }, error: Unimplemented(UnsupportedVisibility { infomask: 2050 }) }
```

2050 is `0x0802`, the `t_infomask` we saw in the hexdump: `HEAP_XMIN_COMMITTED` is missing.
No query has read these rows since their insertion, so nobody has asked the commit log whether their transaction committed, and the answer is not in the page.
This is why we had to stay away from `SELECT`.
We can now give in, and send the page to disk with a `CHECKPOINT`:

```text
bonzai=# SELECT ctid, id, payload, left(non_null_payload, 12) AS starts_with, length(non_null_payload)
bonzai-# FROM t2;
 ctid  | id |    payload    | starts_with  | length
-------+----+---------------+--------------+--------
 (0,1) |  1 | Hello, World! | short        |      5
 (0,2) |  2 |               | after a NULL |     12
 (0,3) |  3 | ab            | xxxxxxxxxxxx |    200
(3 rows)
```

```sql
CHECKPOINT;
```

Four lines of the file's hexdump have changed:

```text
00000000  00 00 00 00 50 26 bf 01  3d 6a 00 00 24 00 a8 1e  |....P&..=j..$...|
00001eb0  00 00 00 00 00 00 00 00  03 00 03 00 02 09 18 00  |................|
00001fa0  00 00 00 00 00 00 00 00  02 00 03 00 03 09 18 05  |................|
00001fd0  00 00 00 00 00 00 00 00  01 00 03 00 02 09 18 00  |................|
```

In the three tuple headers, `02 08` and `03 08` have become `02 09` and `03 09`: `HEAP_XMIN_COMMITTED` is set.
The first line shows that the page also got a new LSN and a new checksum, as the previous post announced.

Our scan now returns the three rows, each with its TID (the 200 `x` of the last one are cut here):

```text
(0,1) Row { id: 1, payload: Some("Hello, World!"), non_null_payload: "short" }
(0,2) Row { id: 2, payload: None, non_null_payload: "after a NULL" }
(0,3) Row { id: 3, payload: Some("ab"), non_null_payload: "xxxxxxxxxxxxxxxxxxxxxxxx[...]" }
```

The same scan fails on `t`, with a `Truncated` error on its first tuple: `t` has two columns where `Row` expects three, and a tuple does not describe itself.

# What's next

Our scan returns the rows of a table, but only because nothing ever updated or deleted them.
A single `UPDATE` is enough to stop it:

```sql
UPDATE t2 SET payload = 'Bye' WHERE id = 1;
```

```text
bonzai=# SELECT ctid, id, payload, left(non_null_payload, 12) AS starts_with FROM t2;
 ctid  | id | payload | starts_with
-------+----+---------+--------------
 (0,2) |  2 |         | after a NULL
 (0,3) |  3 | ab      | xxxxxxxxxxxx
 (0,4) |  1 | Bye     | short
(3 rows)
```

The table still has three rows, but row 1 has moved to `(0,4)`.
After a `CHECKPOINT`, the page holds four tuples:

```text
bonzai=# SELECT lp, lp_off, lp_flags, lp_len, t_xmin, t_xmax, t_ctid, t_infomask2, t_infomask
bonzai-# FROM heap_page_items(get_raw_page('t2', 0));
 lp | lp_off | lp_flags | lp_len | t_xmin | t_xmax | t_ctid | t_infomask2 | t_infomask
----+--------+----------+--------+--------+--------+--------+-------------+------------
  1 |   8136 |        1 |     52 |    743 |    744 | (0,4)  |       16387 |       1282
  2 |   8088 |        1 |     45 |    743 |      0 | (0,2)  |           3 |       2307
  3 |   7848 |        1 |    240 |    743 |      0 | (0,3)  |           3 |       2306
  4 |   7800 |        1 |     42 |    744 |      0 | (0,4)  |       32771 |      10498
(4 rows)
```

The old version of row 1 is still at `(0,1)`.
Its `t_xmax` now holds the transaction that replaced it, its `t_ctid` gives the address of its replacement, and our scan refuses it:

```text
error: Tuple { tid: Tid { block_number: BlockNumber(0), line_pointer_number: LinePointerNumber(1) }, error: Unimplemented(UnsupportedVisibility { infomask: 1282 }) }
```

In the next post, we will look at what updates, deletions and rolled-back inserts leave in a page, and teach our scan to tell the tuples that are still rows from those that are not.
