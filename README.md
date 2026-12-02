# VaultFS

**VaultFS: Design and Implementation of an Inode-Based Replicated Mini File System**

VaultFS is an educational mini filesystem implemented in **C++17**. It stores files in binary virtual disk images, manages files with inodes, and maintains three copies of file-data blocks with CRC32 integrity checking and replica-based recovery.

## Implemented Features (through Phase 4)

- Fixed-size binary virtual disks, each with **256 blocks × 4096 bytes = 1 MiB**.
- Inode-based file management, a superblock, inode/block allocation bitmaps, and direct plus single-indirect block pointers.
- Create, overwrite, read, list, inspect, and delete files using a command-line interface.
- Persistent file contents and filesystem metadata across normal application restarts.
- Three-copy replication of **file-data blocks** across `disk1.bin`, `disk2.bin`, and `disk3.bin`.
- CRC32 checksums of entire 4096-byte blocks; corrupted replicas are repaired from a valid copy during reads when one is available.
- Deliberate single-replica corruption for demonstrating detection and recovery.
- Automated tests for virtual disks, filesystem operations, and replication.

**Scope note:** The primary filesystem's metadata is **not replicated**. Three images on one physical drive do not provide physical-device redundancy. VaultFS is a teaching prototype, not a production filesystem. It does not implement journaling, encryption, nested directories, or full disk-loss reconstruction.

## Technology

- C++17; CMake (3.16+); GCC/MinGW or another supported C++ compiler
- Windows API used for initial VirtualDisk creation
- Git / GitHub for version history

## Project Layout

```text
include/
  VirtualDisk.h
  FileSystem.h
  ReplicaStore.h
src/
  VirtualDisk.cpp
  FileSystem.cpp
  ReplicaStore.cpp
  main.cpp
tests/
  test_virtual_disk.cpp
  test_file_system.cpp
  test_replication.cpp
docs/
  PHASE4_PRESENTATION.md
CMakeLists.txt
README.md
```

## Build and Test (Windows PowerShell + MinGW)

Run these commands from the project root:

```powershell
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
ctest --test-dir build --output-on-failure
```

CTest registers `VirtualDiskTest`, `FileSystemTest`, and `ReplicationTest`. All three tests were **reported passing in the local Phase 4 development environment**; GitHub upload alone does not re-run them.

## Run the Filesystem

From the project root:

```powershell
.\build\vaultfs.exe .\disk1.bin
```

If the primary disk image is absent, the program creates and formats it. It uses `disk2.bin` and `disk3.bin` next to the primary disk image for data replicas. Existing primary disk images are mounted rather than overwritten; invalid ones cause startup to abort. **Back up existing disk images before testing.**

If no command-line argument is given, the program defaults to `disk1.bin` in the working directory.

### CLI Commands

| Command | Effect |
|---|---|
| `help` | Show supported commands |
| `ls` | List files |
| `touch <name>` | Create an empty file |
| `write <name> <text>` | Write text, overwriting existing contents |
| `cat <name>` | Read file; triggers CRC validation and replica repair when possible |
| `rm <name>` | Delete a file |
| `stat <name>` | Display file size |
| `df` | Display free data blocks and inodes |
| `corrupt <disk:1-3> <name> [file-block:0+]` | Corrupt one file-data block replica for testing |
| `exit` or `quit` | Exit the CLI |

### Example: Replication and Recovery

Inside `vaultfs>`:

```text
touch demo.txt
write demo.txt Hello from VaultFS!
cat demo.txt
corrupt 2 demo.txt
cat demo.txt
ls
exit
```

The `corrupt` command changes one selected replica without updating the expected checksum. The following `cat` can detect that mismatch and repair it from a valid replica. This example requires a new or correctly initialized set of disk images.

### Example: Persistence

Restart with the **same primary disk path**:

```powershell
.\build\vaultfs.exe .\disk1.bin
```

Then:

```text
cat demo.txt
```

The stored text should still be available after a normal exit and restart.

## Internal Design (Summary)

- **VirtualDisk:** opens/creates a binary disk image, validates size and block indexes, reads and writes 4096-byte blocks.
- **FileSystem:** manages superblock, inodes, allocation bitmaps, root-directory entries, file block allocation, metadata persistence, and file operations.
- **ReplicaStore:** writes data replicas, keeps CRC32 catalog information, validates reads, and repairs corrupted copies using valid replicas.
- **main.cpp:** wires together the three disks, mounts or formats the primary filesystem, initializes replicas, and runs the CLI.

Refer to [`docs/PHASE4_PRESENTATION.md`](docs/PHASE4_PRESENTATION.md) for the Phase 4 implementation details, demo commands, and known limitations.

## Development Progress

- **Phase 1:** Project setup and build configuration.
- **Phase 2:** VirtualDisk implementation and tests.
- **Phase 3:** Inode-based filesystem, file operations, and persistence.
- **Phase 4:** File-data replication, CRC32 corruption detection, recovery, integration, and tests.

Further reliability and feature work is planned; the next phase's scope is not yet finalized.
