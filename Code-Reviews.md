## Strategies and Heuristics

### Mapping bugs

1. A big block of `destination.Name = source.Name` mapping code is tempting to skim over, but that is exactly where bugs hide. Look at each line for mismatched mappings.

### `using` directives as smells

1. A diff showing a new `using` directive at the top of a file suggests a class has just taken on a new responsibility, perhaps one that should be handled by an injected dependency, instead. (SRP, IoC)
2. An excessive number of `using` directives in one file suggests a class that is doing too much. (SRP)

Edit by PBL