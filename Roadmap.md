Cubes Roadmap
=============

v1.1 – Back to Basics, Back to SQL
----------------------------------

*Objective: narrow focus back to the SQL backend and query generator. Make the core more understandable and maintainable.*

In progress as [sqlrefactor](https://github.com/databrewery/cubes/tree/sqlrefactor).

Main features:

- SQL refactoring – simplification of the SQL generator, decoupling of tightly tied components ([#266](https://github.com/DataBrewery/cubes/issues/266), [#253](https://github.com/DataBrewery/cubes/issues/253))
- Expressions ([#231](https://github.com/DataBrewery/cubes/issues/231)) – attributes can be derived from other attributes and aggregates can be defined using an arithmetic expression instead of just a function

Nice to have:

– PostgreSQL JSON objects ([#263](https://github.com/DataBrewery/cubes/issues/263))



v1.2 – Play Nice
----------------

*Objective: Play nice with the surrounding environment, make Cubes easier to deploy and easier to extend.*

Main features:

- Configuration – rewrite Cubes configuration, don't depend only on `.ini` files, allow configuration using environment variables (for easier deployment) or have external sources of configuration, such as python objects that might read the config from a database
- Plugin system – change the plugin system to be more robust. See [#259](https://github.com/DataBrewery/cubes/issues/259)
- Rethink namespaces ([#256](https://github.com/DataBrewery/cubes/issues/256)) – recursive structure is not very non-tech-user-friendly. Programmers will still be able to find a way how to hack around this potential limitation anyways.

Important Changes:

- Depreciate AggreationBrowser (in its current form)

Nice to have:

- Parameters – have a constant or externally provided variable parameters through workspace or browsing context (owner of browsers) to the expressions. Use case examples: currency conversions rates.
- Immutable model objects ([#282](https://github.com/DataBrewery/cubes/issues/282))

v1.3 – Drill-across
-------------------

- Drill-across ([#245](https://github.com/DataBrewery/cubes/issues/245), [#273](https://github.com/DataBrewery/cubes/issues/273))
Important Changes:

Important Changes

- New aggregation API – through the store or workspace
- New Browser – as a state maintaining object for interactive browsing (for example in iPython notebook)


v1.4
----

- Tags instead of categories, for all model objects

v2.0 – New Model
----------------

- Hierarchies as top-level model objects ([#75](https://github.com/DataBrewery/cubes/issues/75)) – this one is preliminary considered as 2.0 feature, since it might break existing API in non-compatible way
  - No Level objects
  - No hierarchy in dimensions but dimensions in hierarchies