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
