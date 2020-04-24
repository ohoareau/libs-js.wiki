## Locking files to avoid re-generation

The **locked** variables (in **vars**) can be used to avoid the re-generation of a specific file.
When a file is **locked**, no re-generation is triggered for it, and it can be safely updated/changed by hand, without losing the changes after the next re-generation.

### microgen.js

    vars: {
        locked: {
            'package1/dir1/file1.js': true,
            'package1/dir1/file2.json': true,
            'package1/dir2/file3.md': true,
            'package2/file4.txt': true,
        },
    },
    packages: {
        package1: {
            ...
        },
        package2: {
            ...
        },
        ...
    }
