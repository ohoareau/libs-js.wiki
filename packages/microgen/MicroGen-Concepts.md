## Concepts

### Core Concepts

#### Generator

The *Generator* is the main component of MicroGen. This is a generic implementation that is bundled in the Core.
The *Generator* is responsible of processing the main configuration provided by the configuration file, and instantiating all the underlying sub-components such as Packager, Package and others.

The main goal of this component is to orchestrate the generation of the packages directory structures.
As MicroGen can handle multi-projects/packages into the same configuration file, the *Generator* will create one Package model instance for each package listed in the configuration. For each Package instance, a specific implementation based on the type of package will be instantiated, and generation of the package directory structure will be delegated to that instance.

The main input information that are used by the *Generator* are:

- vars: key/value list of variables 
- packages: key/value list of package definition

#### Packager

...

#### Package

...

### Additional Concepts

In addition to core concepts, as MicroGen is extensible, some plugins add other concepts.
You can find the definition of all additional concepts in each of the plugins dedicated documentation

[Plugins Documentation](plugins/Plugins.md)
