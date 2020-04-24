## Presentation

MicroGen is a command line tool written in JS/Typescript that help generating project directory structure based on project type.

MicroGen is aimed to be added as a **devDependency** in your JS project, it will then add a bin script available with NPM/yarn:

### Installation

NPM

    npm install @ohoareau/microgen --save-dev

Yarn

    yarn add @ohoareau/microgen -D

### Configuration

Every configuration is done into a single JS file usually located into your project. You can name it **microgen.js**, at the root of your project directory (as an example):

    echo "module.exports = {}" > ./microgen.js

## Plugins

MicroGen is powered by plugins. Either use Commnunity Plugins, or create your own in your project.

### Community Plugins

Popular Community Plugins are listed in this Wiki in [Popular Community Plugins](MicroGen-Plugins).

To add a plugin to your project, add the package dependency in your `package.json` file, then follow the general plugin activation description below.

### Custom local plugin

To use a custom local plugin, just create directory anywhere in your project (ex: ./.microgen) and put an `index.js` file in it with the following:

    class Package {
        constructor(cfg) {
            this.name = cfg.name;
        }
        generate() {
            return {
                ['dir1/file1.txt']: () => 'This is the content of the file',
            };
        }
    }
    module.exports = class Plugin {
        register(g) {
            // do what you want here, for instance like below, add a packag type (i.e. a packager)
            g.registerPackager('mylocaltype', cfg => new Package(cfg));
        }
    }

### General Plugin Activation Method

To enable any plugin available in your project (either a local plugin or a package.json dependency plugin), just edit your `microgen.js` configuration file:
The `./.microgen` directory is automatically loaded as a plugin if it exists, no need to add it.

    module.exports = {
        plugins: [
            './some-where-in-my-project'   <== use that line to activate a local plugin (with the name of the directory) should start with a '.'
            '@ohoareau/microgen-plugin-js-lambda', <== use that type of line for community plugin referenced in your package.json
            '@js-lambda', <== use that type of line for popular community plugin referenced in your package.json (hosted with @ohoareau/microgen-plugin-* prefix)
            ...
        ],
        packages: {
            ...
        },
        vars: {
            ...
        },
    }


### Usage

When invoked, MicroGen will load your JS configuration file, and parse it to understand the list of packages to generate and how to generate them based on templates.
To launch MicroGen:

NPM

    npm run microgen

Yarn

    yarn microgen

Directly

    ./node_modules/.bin/microgen

### Design Principles

Before diving into the features, we recommend discovering all the concepts behind MicroGen: [Discover MicroGen Concepts](MicroGen-Concepts)

### Receipts

We provide some useful [Receipts](MicroGen-Receipts) to implement popular use cases.
