By default, exporting results in a directory tree compatible with the [3dcam engine](https://github.com/ABelliqueux/3dcam-headers).

This can be overridden at export time with the ['Use Blender filename' option](https://github.com/ABelliqueux/blender_io_export_psx_mesh/wiki/Export-Options).

# Default tree
```
.
├── custom_types.h
├── levels
│   ├── level0.c
│   └── level0.h
└── TIM

2 directories, 3 files
```

# Case of unsaved file

If you try to export a file that hasn't been saved yet, the files will be exported in the current working directory ( the directory from which you're executing blender).

To avoid this, save your file prior to export.