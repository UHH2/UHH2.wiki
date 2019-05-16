Although users can easily read & `ls` files on the DESY Tier 2 dCache (i.e. `/pnfs/desy.de/cms/tier2/store/user/...`), manipulating files (copying, moving, removing) on it requires special commands.

**You can only manipulate files you own!**

## Prerequisite

You must have a valid grid certificate:

```
voms-proxy-init -voms cms
```

## Commands

We use the `gfal` tools to interact with the dCache. These require a special prefix for filenames on `/pnfs`: `srm://dcache-se-cms.desy.de:8443`

> e.g. An argument of `/pnfs/desy.de/cms/tier2/store/user/<CERN USER NAME>/RunII_102X_v1` becomes `srm://dcache-se-cms.desy.de:8443/pnfs/desy.de/cms/tier2/store/user/<CERN USER NAME>/RunII_102X_v1
`

Note that local filenames (i.e. not referring to `/pnfs`, e.g. on `/nfs`) do not need the `srm://...` part.

Some common commands using gfal tools:

- `gfal-chmod`: Change permissions for a file or directory.

- `gfal-copy`: Copy files from source to destination(s). Use `-r` for directories

- `gfal-ls`: Equivalent to the system `ls` command.

- `gfal-mkdir`: Create a directory.

- `gfal-rename`: Rename a file or directory.

- `gfal-rm`: Remove a file, or directory (latter with `-r`).

- `gfal-stat`: Show extended information about a file or directory.

- `gfal-xattr`: List or display a file's extended attributes.

For more information on any command, either do `gfal-xxx -h` or `man gfal-xxx`.


NB If you used `lcg` tools previously, these are now retired in favour of the gfal tools.
