# Archive

`tar.reader` opens immutable input. Call `tar.next(mut reader, receive)` until
it returns `Ok(false)`. Each `Ok(true)` means the callback received one validated
`tar.Entry` and a view of its entire body, including a zero-length view for an
empty file. The entry and body are borrowed only for the call. Padding is
checked on the following advance, so finish the walk before committing effects.
`tar.stream` uses the same parser with separate entry and body chunk callbacks
for sources that supply contiguous ranges.

`Entry.name` preserves the exact path bytes even for names outside UTF-8.
`Entry.name_utf8` tells whether the resolved path is valid UTF-8, including
any USTAR prefix or PAX replacement. A byte-oriented consumer can copy the
validated bytes directly. A consumer that requires text can reject a false
result without losing the original name.

`tar.write(members, caps, source, mut output, drain)` sorts names by unsigned
byte order and appends the archive to the caller's byte list. For each body
range, `source` gets the original member index, offset, length and a function
to call exactly once with the requested bytes. The result is the archive
size, excluding any original contents of `output`.

To keep the archive, leave the list unchanged in `drain` and return `Ok(())`.
For streaming, start with an empty list, consume the whole list on each call,
then clear it before returning success. A pending group of headers and padding
or a body range takes at most 32 KiB. An extended header's PAX records can
take up to the entry limit. On refusal leave the list unchanged. The writer
removes unaccepted bytes, stops output and returns the first error. Earlier
accepted output may be a partial archive.

`tar.file` sets mode 0644, zero ownership and empty owner names. Supply the mtime explicitly. The reader
and writer accept USTAR and PAX path, linkpath, size and nanosecond mtime.
The reader applies PAX global headers as POSIX does, and a global record with
an empty value deletes that keyword. GNU and V7 headers and sparse members
are `Unsupported`. A star header, a second extended header before a member, a
NUL in a PAX keyword and nonzero bytes after the two zero end blocks are
`Invalid`, and a stream without those blocks is `Truncated`. A PAX time needs a
digit on both sides of its point, and one with nonzero digits past the ninth is
`Unsupported`: Go drops them. Header numbers are octal, with only NULs and spaces
after the digits. Base-256 numbers, and digits after a NUL, are `Invalid`.

`zip.read` uses a seekable source and delivers members in physical order. It
needs the central directory: a ZIP that does not close with an end record, such
as one cut between two entries, is `Truncated`. It checks the directory against
the local headers before decoding data. Fields that differ, an entry the
directory omits and bytes after the end record are `Invalid`, and intersecting
records are `Overlap`. A ZIP64 locator signature directly before the end record
always selects the ZIP64 directory, even when it is the tail of an entry comment.
Other data may stand before and between records, as in a self-extracting program. A
local header there with a name, an assigned method and room for its data is an entry
the directory omits.

For selective reads, `zip.directory(take input, caps, depth)` binds the validated
index to the supplied bytes. Start at depth zero and increment it for each
nested archive. Opening checks declared sizes and ratios without decompressing
members. It rejects links, duplicate paths (including a file and directory of
the same name) and files used as parent directories.

`zip.members(dir)` lists metadata in physical order. `zip.lookup(dir, name)`
matches exact path bytes. Use `zip.part(mut dir, name)` for a verified body or
`zip.stream_part(mut dir, name, sink)` for chunks. Unknown names return
`Missing` on read and folders return `Invalid`. Keep sink results private until
the call succeeds because the final length and CRC can still fail. Save any
application error outside the sink before returning an archive error to stop it.

Only central header bytes are lookup keys. Reading a member returns
`NameConflict(name)`, before any data is delivered, if its local and central
names contradict one another or another entry claims its name. Other members
stay readable, while structural errors refuse the whole directory. The full
reader requires local and central headers to agree. A version 1 Unicode Path
field (0x7075) with a matching name CRC and valid UTF-8 also claims a name;
unknown versions and stale CRCs are ignored. ASCII and flagged UTF-8 names must
agree with their Unicode spelling. An unflagged non-ASCII name has an unknown
code page, so a different Unicode spelling alone does not contradict it. A
differing UTF-8 flag alone is harmless for the same valid name.

Each directory has one step budget for opening and all reads. `total_bytes`
bounds both the sum of declared sizes and, independently, the sum reserved by
reads. Repeated and aborted reads spend the full declared size each time.

`zip.read_local` reads local records from a forward-only source without a
directory. **It cannot notice missing entries:** a stream cut between two
records reads as complete. Use it only for a ZIP that never had a directory, or
when the length is known some other way. It can find Deflate and Zstd descriptor
boundaries and buffers those entries within the configured bounds. A stored
entry with a descriptor needs its size in a local header or central directory.
Unix mode information is available only through the central directory.
`zip.write` emits Store, Deflate or Zstd method 93 in input order, and
automatically uses ZIP64 at the format's size, offset or count limits.
Each method 93 entry is an independent level 1 Zstandard frame with content
size, checksum and no dictionary. The writer reuses one encoder per archive.
It returns `WindowLimit` before emitting an entry whose advertised window
(the smaller of the entry size and 128 KiB) exceeds `zstd_window_bytes`.
The frame also has to fit the remaining `input_bytes` budget.

Both readers use `limits.defaults()` or caller-supplied limits. Pass depth
zero for the outer archive and increment it when opening an embedded archive.
Nested files are emitted as data. Source callbacks must supply exact ranges
from one immutable archive. A failed call can leave a prefix in receiver or
writer callbacks. Commit extracted files only after a successful return.
Resolve filesystem paths beneath the extraction root without following
existing symlinks. The readers reject absolute and parent-relative symlink
targets. TAR hard links and special file types, encrypted ZIP entries and
multi-disk ZIP files are unsupported.

## Unix archives and Debian packages

`ar.read(bytes, caps)` returns members in wire order, including their name,
body, mode, owner IDs and timestamp. It skips symbol indexes, resolves GNU
`//` table references at name boundaries, and removes BSD `#1/` inline names
and their NUL padding from the body. It checks numeric fields, exact body
sizes and the newline after an odd-sized record. Member names must be
UTF-8 and pass the archive path checks.

Use `ar.directory(bytes, caps, name_bytes)` to inspect ordinary and GNU thin
archives without copying bodies. Each physical record counts against
`caps.entries`, including GNU name tables, GNU 32-bit and 64-bit symbol tables
and BSD indexes. The GNU name table and the sum of decoded names each have a
`name_bytes` limit. `ar.find_member(records, name)` finds the first matching
span. `ar.member_data(bytes, span)` borrows inline data from the same input.
An `External` span has offset zero and retains its declared size. Reading
its body, materializing a thin archive or extracting one returns `Unsupported`.

`ar.file(name, body)` sets mode 0644 and zero owner IDs and timestamp.
`ar.write(members, format, caps)` preserves order and metadata. Choose
`Gnu` for a long-name table, `Bsd` for aligned inline names or `Common` for
plain names up to 16 bytes. The writer emits no linker symbol index.

`ar.deb(bytes, caps)` inspects the three-member Debian 2.0 layout. It checks
the version, order and TAR suffixes and returns the encoded `control` and
`data` members. `ar.write_deb` takes these members and builds the envelope.
For an XZ payload, pass the member body to `xz.decode`. TAR inspection is
a separate step. Packages with extra members fall outside this profile.

## Extraction preflight

Use `safe_extract.inspect_tar`, `inspect_zip` or `inspect_ar` with immutable
bytes and the same `limits.Limits` as the eventual read. Each runs the
format reader and checks the whole path set before any filesystem work.
Duplicate paths return `Overlap`. A file or link cannot be used as a parent
directory, including when a child appears first. Existing TAR and ZIP
readers retain their stricter spelling rules and TAR still refuses hard links.

For a separate entry feed, use `safe_extract.new(ExtractLimits(...))` and
call `safe_extract.entry` with the name, kind, link target (empty for ordinary
entries), expanded size and packed size. It returns the normalized relative
path and charges the count, total bytes and per-entry expansion ratio.
Hard links must refer to an earlier regular file. Supply verified sizes and
enforce the limits while decoding any untrusted compressed data.

`safe_extract.safe_path(name, depth)` drops repeated separators and single
dots. It rejects empty results, absolute paths, parent components, NUL,
backslashes, colons and components ending in a space or dot. Comparisons are
byte-exact. Callers must also handle filesystem aliases such as case folding
and reserved device names, and open beneath a confined root without following
existing links. None of these functions writes files.

## XZ

`xz.decode(bytes, caps)` verifies complete XZ streams, including concatenation,
stream padding, block sizes, index records and backward sizes. Each block
must have one LZMA2 filter. Both stored and range-coded chunks are supported,
including probability, property and dictionary resets. Delta and BCJ filter
chains return `Unsupported`. The decoder accepts check IDs for none, CRC32,
CRC-64/XZ and SHA-256. A stream with no data check provides no payload
integrity guarantee. `xz.crc64`, `xz.encode_vli` and `xz.decode_vli` are
available separately.

Input and total output limits cover all streams. Entry count, entry bytes
and ratio apply to blocks. Steps count streams, blocks and chunk controls.
Each block must declare a dictionary no larger than `xz_dictionary_bytes`
(32 MiB by default), or decoding returns `WindowLimit` before reading chunks.
Decoded output supplies dictionary history within the declared window.
The decoder returns bytes only after all checks pass.

## Fixture sources

`interop.hirsel` compares the writers to GNU binutils 2.42 `ar rcD`,
LLVM 18.1.3 `llvm-ar --format=bsd rcD` and dpkg-deb 1.22.6
`SOURCE_DATE_EPOCH=0 dpkg-deb -Zxz --root-owner-group -b`. The thin fixture
uses `ar rcDT thin.a first.o quite-a-long-name.o` with the three bytes `odd`
and four bytes `even`. The ordinary ar inputs are
`a` with bytes `abc` and `a rather long file name` with bytes `hello`.
XZ Utils 5.4.5 encoded 300 copies of `archive test\n` with
`-T1 --block-size=1200 --lzma2=lc=2,lp=2,pb=4` and 9,000 copies of bytes
0 through 255 with `-T1 --lzma2=dict=64KiB`. The latter continues the
decoder state across a compressed chunk boundary. See `NOTICES.md` for the
upstream XZ vectors.


The literals in `fixtures.hirsel` are generated archives containing data
created for this test in this repository. They use the repository's license.
GNU tar 1.35 is GPL-3.0-or-later, bsdtar 3.7.2 is BSD-licensed, Info-ZIP
Zip 3.0 has the Info-ZIP license, and CPython 3.14 is PSF-licensed. The
fixtures contain archive bytes produced by those programs.

In an empty input directory, create the fixture files, then run these
commands. The TAR blocking factor removes extra terminal padding. bsdtar
can record the input filesystem's atime and ctime. Those values do not
affect the conformance check.

```sh
python3.14 - <<'PY'
from pathlib import Path
import os

entries = {
    "a.txt": b"archive interop\n",
    "p" * 110 + ".txt": b"long name\n",
    "compressed.bin": bytes(range(256)) * 150,
}
for name, data in entries.items():
    Path(name).write_bytes(data)
    os.utime(name, ns=(1700000000123456789, 1700000000123456789))
PY

tar -b 1 --format=ustar --owner=0 --group=0 --mtime=@0 -cf ../gnu-ustar.tar a.txt
tar -b 1 --format=posix --pax-option=delete=atime,delete=ctime \
    --owner=0 --group=0 --mtime=@-0.25 -cf ../gnu-pax.tar p*.txt
bsdtar -b 1 --format=ustar --uid=0 --gid=0 -cf ../bsd-ustar.tar a.txt
bsdtar -b 1 --format=pax --uid=0 --gid=0 -cf ../bsd-pax.tar p*.txt
zip -Xq -Z deflate ../info-zip.zip compressed.bin
```

Create the Python ZIP fixtures with CPython 3.14. The short forward-only
fixtures end just before the central directory.

```python
from io import BytesIO
from pathlib import Path
from zipfile import ZipFile, ZipInfo, ZIP_DEFLATED, ZIP_STORED, ZIP_ZSTANDARD

text = Path("a.txt").read_bytes()
plain = Path("compressed.bin").read_bytes()

class ForwardOnly(BytesIO):
    def seekable(self):
        return False

    def seek(self, *args):
        raise OSError("forward-only sink")

def descriptor_zip(include_store):
    wire = ForwardOnly()
    with ZipFile(wire, "w") as archive:
        if include_store:
            archive.writestr("a.txt", text, compress_type=ZIP_STORED)
        member = ZipInfo("compressed.bin")
        member.compress_type = ZIP_DEFLATED
        with archive.open(member, "w", force_zip64=True) as entry:
            entry.write(plain)
        archive.writestr("z.txt", text, compress_type=ZIP_ZSTANDARD)
    return wire.getvalue()

def local_records(wire):
    return wire[:wire.index(b"PK\x01\x02")]

Path("../python.zip").write_bytes(descriptor_zip(True))
Path("../local-descriptors.zip").write_bytes(
    local_records(descriptor_zip(False)))

wire = BytesIO()
with ZipFile(wire, "w") as archive:
    archive.writestr("a.txt", text)
inner = wire.getvalue()
with ZipFile("../nested.zip", "w") as archive:
    archive.writestr("inner.zip", inner)
    archive.writestr("b.txt", text)
Path("../local.zip").write_bytes(local_records(inner))
```

The `python_checked_*` fixtures are outputs of `written_tar(false)`,
`written_zip(false)` and `written_zip(true)` from the law. CPython 3.14
`tarfile.extractfile` verified the TAR names, bytes, mtimes and zero
ownership. `zipfile.read` and `testzip` verified both ZIP layouts and
methods 0, 8 and 93. The law also writes the TAR in reversed input order and
checks that the bytes match.

## Go testdata

`suite/go` vendors Go's `src/archive/tar/testdata` and `src/archive/zip/testdata`
at golang/go `ebe2feefc400f813aefdc8a036e66d2619da6649` (BSD-3-Clause,
`suite/go/LICENSE`). `go_suite.hirsel` gives each file one row. A file Go reads
must read the same here: the members, kinds, sizes, times, link targets and
contents that Go's tests state. A file Go rejects must be rejected here too.
A file Go reads but this package leaves out of scope must be refused with the
error its row names. The tally is 103 files:

- TAR (46): 8 read, one read with POSIX global headers, 2 read once the end
  blocks are appended, 8 rejected as Go rejects them, 23 refused, 2 content
  oracles and 2 skipped because they are bzip2-compressed and std has no bzip2
  decoder. The 23 refusals are 19 GNU, V7, hard-link, device or sparse
  headers, one star header, one ambiguous run of PAX headers, and 2 streams
  truncated after their headers.
- ZIP (33): 24 read, 2 rejected, 6 refused (bytes before the first record or
  after the end record, inconsistent end records, and a symbolic link to
  `../target`) and one content oracle.
- Zip64 goldens (24 gzip-compressed sparse images with a member of 4 GiB or
  more): the default limits refuse every one.

`go_tar_truncation` ports TestReadTruncation's 40 truncated streams. Hirsel
must fail wherever Go fails, and read the same member count wherever it reads.

## Use and verification

The package identity is `hirsel.ai/archive`. It depends only on the installed
Hirsel toolchain's `std@1`. Run its conformance law from the repository root:

```sh
hirsel test . --all --locked --rerun --grant Fs --fixture suite=suite
```

### Selective ZIP conformance and workload

`zip_selected_go` exercises all 32 ZIP inputs in the table above. For 23 it
checks the full scan against Go, then reads each body by name in reverse
order and checks the metadata and every byte against the scan. The two
rejections and six policy refusals are the same as for the scan (each
reason is beside its row in `zip_rows`). One additional refusal is
`dupdir.zip`. Go and the sequential reader can enumerate both `a/b` and
`a/b/`. The selective reader refuses that file and folder collision as
`Overlap`. The PNG is an oracle. The 24 sparse Zip64 images use the
range reader since they are virtual archives. `zip_part_edges` tests the
in-memory reader with both widths, every proper prefix, inconsistent
64-bit fields and a declared expansion above the ratio limit.

The `bench` program reads an archive on stdin and writes the complete
requested body on stdout. Compare `part` with `scan` on archives with a
unique regular member of that name. Each mode allows 10,000 entries
and uses the other default limits. From the
repository root, run

```sh
hirsel build bench --release --frozen -o bench/run
bench/run part shared.xml < input.zip > selected
bench/run scan shared.xml < input.zip > scanned
cmp selected scanned
```

For the late-member workload use Deflate level 6 and 9,999 entries
`p0000` through `p9998`, each four copies of bytes 0 through 255. End with
`shared.xml`, a UTF-8 `<sst xmlns="urn:labels">` containing 1,024 or 32,768
copies of `<si><t>item 00000000 &amp; café</t></si>` numbered from zero
in eight decimal digits without whitespace between elements, then `</sst>`.
Compare both outputs with the original XML. Only the last member's
compressed bytes should be decoded by `part`. Count transport of the
archive itself separately from accesses to compressed bodies.
The program reports cold process state and byte counts to stderr for
`hirsel-perf`. Visited bytes count expanded member data, including bodies
discarded by the scan. Returned bytes count the requested body.
