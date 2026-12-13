# DragonKey EROFS Editor (erofs-qt)

A tool to read, extract, edit and create Android EROFS images. Sparse images and super.img (dynamic partitions) can be opened directly.

**Made in Myanmar** — by Ko Nine

## Download

Get the files from the [Releases](../../releases/latest) page.

| File | For |
|---|---|
| `erofs-editor-window-x86-gui.zip` | Windows GUI tool (tree view, hex/text editor, progress) |
| `erofs-editor-linux-x86_64.tar.gz` | Linux command-line tool (64-bit) |

---

## Linux usage

### Requirements
- x86_64 (64-bit) Linux
- glibc 2.34 or newer (Ubuntu 22.04+, Debian 12+, Fedora 35+, Arch, Linux Mint 21+)
- No separate Qt install needed (bundled in `lib/`)

### Install

```bash
tar xzf erofs-editor-linux-x86_64.tar.gz
cd erofs-qt-linux-x86_64
chmod +x erofs-qt
./erofs-qt --help
```

To run `erofs-qt` from any folder:

```bash
sudo mkdir -p /opt/erofs-qt
sudo cp -r erofs-qt lib /opt/erofs-qt/
sudo ln -sf /opt/erofs-qt/erofs-qt /usr/local/bin/erofs-qt
erofs-qt --help
```

> Keep `erofs-qt` and `lib/` together. If you copy `erofs-qt` alone, it will fail to find `libQt5Core.so.5`.

### Example session

Image info and the partition list of a sparse `super.img`:

![info and lpinfo](screenshots/linux-01-info-lpinfo.png)

List, read and extract a partition inside `super.img`:

![ls, cat and extract](screenshots/linux-02-ls-cat-extract.png)

Replace and add files directly inside `super.img`, verify, export a partition and convert sparse to raw:

![replace, add, verify, lpextract, unsparse](screenshots/linux-03-edit-super.png)

### Read

```bash
erofs-qt info    system.img                      # image info (block size, compression, checksum)
erofs-qt ls      system.img /system/bin -l       # long listing: mode, owner, size, date
erofs-qt ls      system.img / -R -l              # recursive listing
erofs-qt cat     system.img /system/build.prop   # print file content
erofs-qt cat     system.img /system/bin/sh > sh.bin
erofs-qt verify  system.img                      # read and check every file (alias: fsck)
```

### Extract

```bash
erofs-qt extract system.img out                  # writes out/ + out.erofs-meta
erofs-qt extract system.img out --path /system/etc
erofs-qt extract system.img out --meta my.meta
erofs-qt extract system.img out --host-symlinks  # create real symlinks
erofs-qt get     system.img /system/etc ./etc_copy   # copy one file/folder, no metadata
```

The `.erofs-meta` file stores owner, mode, SELinux labels, symlinks, device nodes and hard links.

### Create

```bash
erofs-qt create out system_new.img               # uses out.erofs-meta automatically
erofs-qt create out system_new.img --meta my.meta
erofs-qt create out system_new.img -z lz4hc,12   # strongest compression
erofs-qt create out system_new.img -z lz4        # fast
erofs-qt create out system_new.img -z none       # no compression
erofs-qt create out system_new.img --sparse      # Android sparse image (for fastboot)
erofs-qt create out system_new.img -b 4096 -L system -T 1700000000 --all-root
```

`mkfs` is an alias for `create`.

### Edit

Edit commands rewrite the image. Add `-o new.img` to keep the original untouched.

```bash
erofs-qt rm       system.img /system/app/Bloat /system/priv-app/Junk -o system_new.img
erofs-qt add      system.img hosts /system/etc/hosts
erofs-qt add      system.img MyApp /system/app/MyApp --mode 0644 --uid 0 --gid 0
erofs-qt add      system.img hosts /system/etc/            # trailing / keeps original name
erofs-qt mkdir    system.img /system/etc/custom --mode 0755
erofs-qt symlink  system.img /system/bin/toybox /system/bin/mytool   # TARGET LINKPATH
erofs-qt chmod    system.img 0755 /system/bin/mytool
erofs-qt chown    system.img 0:2000 /system/bin/mytool             # UID:GID
erofs-qt setxattr system.img /system/etc/hosts security.selinux u:object_r:system_file:s0
erofs-qt rmxattr  system.img /system/etc/hosts user.comment
```

### Replace content and patch bytes

```bash
erofs-qt replace system.img /system/build.prop build.prop          # keeps owner/mode/SELinux
erofs-qt replace system.img /system/build.prop build.prop --keep-time
erofs-qt patch   system.img /system/lib64/libfoo.so 0x1F40 bytes.bin   # overwrite at offset
erofs-qt patch   system.img /system/lib64/libfoo.so 4096 --hex "DE AD BE EF"
```

### Sparse and super.img (dynamic partitions)

All commands above work on sparse images directly. For super.img, add `--part NAME`.

```bash
erofs-qt lpinfo    super.img                                    # partition list (lpdump)
erofs-qt ls        super.img /system --part system_a -l
erofs-qt extract   super.img out --part system_a
erofs-qt replace   super.img /system/build.prop build.prop --part system_a -o super_new.img
erofs-qt rm        super.img /system/app/Bloat --part system_a -o super_raw_new.img --raw
erofs-qt rm        system_sparse.img /system/app/Bloat          # sparse in, sparse out
erofs-qt lpextract super.img vendor_a vendor_a.img              # (lpunpack)
erofs-qt lpextract super.img vendor_a vendor_a.img --sparse
erofs-qt unsparse  super_sparse.img super_raw.img               # (simg2img)
erofs-qt sparse    super_raw.img super_sparse.img -B 4096       # (img2simg)
```

### Options

| Option | Meaning |
|---|---|
| `-z none\|lz4\|lz4hc[,1-12]` | compression (default `lz4hc,9`; edits of an uncompressed image stay uncompressed) |
| `-b SIZE` | block size (default 4096) |
| `-L LABEL` | volume label (up to 16 bytes) |
| `-U UUID` | volume UUID |
| `-T SECONDS` | set every file's mtime |
| `--all-root` | set every owner to 0:0 |
| `--ignore-nsec` | drop sub-second timestamps |
| `-o FILE` | write the result to a new file |
| `--part NAME` | partition inside super.img |
| `--sparse` / `--raw` | output format (default: same as source; raw for `create`) |
| `--meta FILE` | metadata file (extract/create) |
| `--path PATH` | folder to extract |
| `--mode`, `--uid`, `--gid` | permissions and owner for add/mkdir |
| `--hex "..."` | hex bytes for patch |
| `--keep-time` | keep mtime on replace/patch |
| `-B SIZE` | sparse block size |
| `-v` | verbose output |

### Notes
- Use `/` in paths inside the image.
- Keep the `.erofs-meta` file after extracting; `create` uses it to restore owners, modes and SELinux labels.
- A rebuilt partition must fit in the space reserved for it in super.img.
- To boot a modified partition on a phone, you need a vbmeta with verity disabled.

### Troubleshooting

| Error | Fix |
|---|---|
| `GLIBC_2.34 not found` | Your Linux is too old. Use Ubuntu 22.04 or newer. |
| `libQt5Core.so.5: cannot open` | Keep `erofs-qt` and `lib/` in the same folder. |
| `Permission denied` | Run `chmod +x erofs-qt`. |

---

## Windows GUI usage

![Main window](screenshots/02-browse.png)

### Install
Unzip `erofs-editor-window-x86-gui.zip` and run `erofs-qt-gui.exe`. Keep the DLLs in the same folder. No Qt install needed.

### 1. Open an image
Click **Open image** and choose a `.img` file. Raw EROFS, sparse images and `super.img` are all supported.

When you open a `super.img`, the **Super partitions** window lists every partition with its group, size and filesystem:

![Super partitions](screenshots/01-super-partitions.png)

- **Open** – open the selected EROFS partition for browsing and editing
- **Export raw .img...** – save the partition as a raw image (like `lpunpack`)
- **Export sparse .img...** – save the partition as a sparse image

Empty slot partitions (`_b`) are greyed out.

### 2. Browse
- The folder tree is on the left; the file list on the right shows size, type, permissions, owner and date.
- Type a path in the address bar, or use the **↑** button to go up.
- Use **Filter names...** to search the current folder.
- The status bar shows the source file, partition, format (`[sparse]`), block count, compression and file count.

### 3. Edit files
| Toolbar button | What it does |
|---|---|
| **Extract all** | Extract the whole image to a folder (with `.erofs-meta`) |
| **Extract selected** | Extract only the selected files/folders |
| **Add files** | Add files or folders into the current folder |
| **Replace file** | Replace a file's content with another file (owner, mode and SELinux label are kept) |
| **Hex view / edit** | Open the file editor |
| **Delete** | Delete the selected files/folders |
| **Create image from folder** | Build a new EROFS image from a folder |

Right-click in the tree or list for the same actions.

### 4. File editor (Hex and Text)

![File editor](screenshots/03-file-editor.png)

- **Text** tab – edit text files such as `build.prop`. Encoding (UTF-8 / Latin-1) and line endings are kept.
- **Hex** tab – select bytes with the mouse or Shift+arrows, then:
  - **Fill selection** (Ctrl+Shift+F) – fill with `00` or any byte
  - **Write hex** (Ctrl+I) – type new hex bytes, e.g. `DE AD BE EF`
  - **Delete** key – fill the selection with `00`
  - **Go to**, **Select range** (Ctrl+L), **Find** (hex like `7F 45 4C 46` or `"text"`), **Undo**
- **Replace whole file** / **Write file at cursor** – use bytes from another file
- **Save copy as** – save the edited file to your PC
- Click **Apply changes** to keep the edit. The title shows `*` while there are unsaved changes.

### 5. Save (rebuild image)
Click **Save (rebuild image)**:

![Rebuild image](screenshots/04-rebuild.png)

- **Compression** – LZ4HC (best for Android), LZ4, or none; level 1–12
- **Block size** – keep 4096 for Android
- **Drop sub-second timestamps** – slightly smaller image
- **Output file format** – same as source, raw or sparse

When the image is inside `super.img`, only that partition is rewritten; the other partitions and LP metadata stay the same. Progress is shown and can be cancelled:

![Rebuilding](screenshots/05-progress.png)

> The rebuilt partition must fit in the space reserved in `super.img`. If it is too large you get an error and your edits stay open, so you can remove something and try again.

### Tools menu
- **Super partitions** – open the partition list again
- **Convert sparse → raw** / **Convert raw → sparse**

## Credits

This tool would not exist without these projects:

- **[erofs-utils](https://github.com/erofs/erofs-utils)** — by Gao Xiang and the EROFS contributors.
  The on-disk format, the compressed-data map logic and the image layout in this tool are ported from erofs-utils to Qt C++.
- **[LZ4](https://github.com/lz4/lz4)** — by Yann Collet.
  LZ4 and LZ4HC compression/decompression (BSD-2-Clause).
- **[Qt](https://www.qt.io/)** — by The Qt Company and the Qt Project.
  GUI and core framework (LGPLv3, dynamically linked).
- **Android sparse image and liblp (super.img) formats** — from the Android Open Source Project.

Thank you to all of them.

## License

Third-party licenses (erofs-utils — GPL-2.0-or-later / Apache-2.0, LZ4 — BSD-2-Clause, Qt — LGPLv3) are in the `LICENSES/` folder of each download.
