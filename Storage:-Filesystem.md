## Filesystem
This storage store item directly to on the disk using filesystem.

#### options:
  + **BASEPATH**: *(mandatory)*
The root folder under witch all the backup will be drop.

#### exemple:
```
IB_STORAGE_disk_TYPE="fs"
IB_STORAGE_disk_BASEPATH="/backup" # No trailing slash
```

#### storage tree:
```
BASEPATH
├── task1
│   ├── date1
│   │   ├── item1
│   │   └── item2
│   └── date2
│       ├── item1
│       └── item2
└── task2
    ├── date1
    │   ├── item1
    │   └── item2
    └── date2
        ├── item1
        └── item2
```

