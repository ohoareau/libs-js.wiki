## Files Plugin

### microgen.js

    plugins: [
        '@files',
    ],
    packages: {
        mypackage: {
            type: 'files',
            files: {
                'f1.txt': 'This is the content of the file',
                'f2/index.js': 'module.export = {};',
                'f3/f4/f5.json': JSON.stringify({a: 12, b: 'Hello world !'}),
            },
        },
    }