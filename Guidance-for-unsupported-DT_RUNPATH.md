This page exists to provide guidance for errors related to unsupported `DT_RUNPATH`.

You might be here because you encountered the following error:
```
staticx: /path/to/libfoo.so uses unsupported DT_RUNPATH ('/usr/loca/lib').
See TODO
```

The underlying issue is described in detail in [#169](https://github.com/JonathonReinhart/staticx/issues/169). The RUNPATH auditing check which emits this error was added in [#173](https://github.com/JonathonReinhart/staticx/pull/173).

You're receiving this error because one of the libraries that would be included in your staticx archive (either directly, or perhaps via your PyInstaller application bundle) uses a feature of the GNU dynamic linker/loader called `RUNPATH`. This dynamic section entry is similar to `RPATH` in that it allows a dynamic executable/library to augment/override the preconfigured library path list of the dynamic loader (`ld.so`). 

TODO