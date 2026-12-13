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

## Windows GUI

Unzip `erofs-editor-window-x86-gui.zip` and run `erofs-qt-gui.exe`. Keep the DLLs in the same folder.

- **File → Open**: `.img`, sparse images, super.img (you will be asked to pick a partition)
- Right-click in the tree or list view: Extract, Replace, Delete, Add, Hex/Text editor
- **Tools**: Super partitions, Convert sparse ↔ raw
- **File → Save as**: choose raw or sparse output

## License

Third-party licenses (Qt — LGPLv3, LZ4 — BSD-2-Clause) are in the `LICENSES/` folder of each download.
