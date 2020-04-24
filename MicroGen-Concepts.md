## Preamble

Code Generation is an old topic and not a new one. MicroGen is yet an other tool to generate code.
MicroGen is probably not the best one to handle all case in all context. It is well suited for generating directory structure of project source code in a multi-package/project repository, often called **mono-repository**.

The main workflow of the MicroGen tools is as easy as :

1. read the config file
2. modelize in memory the list of packages to generate
3. for each package modelized, each having a specific type, trigger the generation of this package using the specific packager that will return the list of files to generate
4. merge the complete list of files to generate returned by all the packagers
5. generate each file in the list in the same directory structure (i.e. in the target directory)

## Core Concepts

### Generator

The *Generator* is the main component of MicroGen. This is a generic implementation that is bundled in the Core.
The *Generator* is responsible of processing the main configuration provided by the configuration file, and instantiating all the underlying sub-components such as Packager, Package and others.

The main goal of this component is to orchestrate the generation of the packages directory structures.
As MicroGen can handle multi-projects/packages into the same configuration file, the *Generator* will create one Package model instance for each package listed in the configuration. For each Package instance, a specific implementation based on the type of package will be instantiated, and generation of the package directory structure will be delegated to that instance.

The main input information that are used by the *Generator* are:

- vars: key/value list of variables 
- packages: key/value list of package definition

### Plugin

The *Generator* can have multiple plugins that enable packagers.
See [Plugins](MicroGen-Plugins).

### Packager

A **Packager** is a factory that will instantiate a dedicated **Package** for the requested type for a package.

### Package

A **Package** is the model entity (in memory) that describe a specific package to generate. It is instantiated by the **Packager** (specialized by type).
There are different implementations of **Package** depending on the Packager that was used.

A **Package** is a plugin that will handle a specific type of package. For instance, if you want to generate an AWS Lambda compatible Python project, you will use the Package specialized for that. The same if you want to generate an AWS Lambda compatible JS package.

Each **Package** is implemented differently and is responsible of reading the configuration provided for the package and returning the list of files to create with a creator function for each of it.

It is important to understand that the generation of files is not directly triggered by the **Package**, instead a **Package** is supposed to return the list of files to generate, and the generation will be processed by the main component: the **Generator**.

## Additional Concepts

In addition to core concepts, as MicroGen is extensible, some plugins add other concepts.
You can find the definition of all additional concepts in each of the plugins dedicated documentation

[Plugins Documentation](MicroGen-Plugins)
