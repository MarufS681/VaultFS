# VaultFS Phase 4 — presentation and limitations

## Implementation

- `disk1.bin`: existing Phase 3 superblock, inode table, bitmap, directory and file-data blocks.
- `disk2.bin`, `disk3.bin`: copies of file-data blocks only; block 0 stores redundant CRC32 catalogs and fixed logical-to-physical mappings.
- Data are assigned the SAME physical block number on all three disks; catalog records preserve this mapping persistently.
- CRC32 is calculated for the ENTIRE 4096-byte block (including zero padding).
- On `cat`, each copy is independently checked against the catalog. If at least one is valid, invalid copies are repaired automatically.
- `corrupt <disk> <filename> [file-block]` flips a byte only in the requested disk's file-data block. `file-block` is 0-based.
- Phase 3 file commands and existing primary filesystem layout are preserved.
- An existing Phase 3 disk can be seeded into newly created disk2/disk3 if both are absent. Back up your data first.

## Demo (fresh workspace)

On Windows using MinGW in the project root:

```powershell
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
ctest --test-dir build --output-on-failure
.\build\vaultfs.exe disk1.bin
```

In VaultFS:

```text
touch demo.txt
write demo.txt Hello from three copies!
cat demo.txt
corrupt 2 demo.txt
cat demo.txt
corrupt 1 demo.txt
corrupt 3 demo.txt
cat demo.txt
ls
df
exit
```

Restart with the SAME filename `disk1.bin`; the replica names are `disk2.bin`, `disk3.bin` in the same folder:

```powershell
.\build\vaultfs.exe disk1.bin
```

Then `cat demo.txt` to demonstrate persistence.

## Boundaries and safety

- The metadata remains single-disk and is NOT protected by replication.
- The replica catalog is redundant across disk2/disk3 but updates are not transactional or crash-atomic; abrupt shutdown during writes can cause a catalog mismatch and refuse mounting.
- CRC32 detects ordinary accidental changes, not malicious tampering or cryptographic integrity attacks.
- The program needs all 3 disk files on startup and refuses divergent/missing existing catalogs; this is NOT a high-availability fault-tolerant filesystem.
- This is an educational prototype; do not use for valuable files. Keep separate backups.
- New Phase 4 content writes may fail if a replica cannot be written; older Phase 3 filesystem metadata COW and commit limitations remain.
- Initial new-data writes may leave orphan blocks after failed operations. The data must not be treated as crash durable.
- Directory hierarchy (`mkdir`, `cd`) is not part of this phase; Phase 3 root-level files only.

## GitHub upload

Upload only changed `.cpp`, `.h`, `CMakeLists.txt`, `tests/test_replication.cpp`, and `docs/PHASE4_PRESENTATION.md` to BOTH repositories using GitHub website. Do not upload `.bin`, `build/`, or `.phase3.bak` files. Suggested commit: `feat: add Phase 4 data replication CRC32 and replica recovery`.

## Verification status

The preexisting Phase 3 repository was inspected. The distributed overlay requires application to your local Phase 3 source and a Windows MinGW build before claiming Windows compatibility. Do not claim Phase 4 has passed Windows CTest until you have run it.
