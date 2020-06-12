Welcome to the klgp wiki!

This system is composed of three kinds of objects; types, environments and functions. The most important are outlined below.

## Types 
- **EAType** 
-- Defines what flow of evolutionary algorithm 
- **PopType**
-- Defines structure for storing current set of individuals, and selecting individuals for mutation/crossover
- **Genotype**
-- Defines encoding of an individual
- **Phenotype**
-- Defines the 'behavior' of an individual
- **FitType**
-- Defines the fitness of an individual (likely 1 or more floating point numbers, depending on # of objectives)

## Environments
- DevelEnv
- EvalEnv

## Functions
- develop(Genotype) -> Phenotype
- evaluate(Phenotype) -> FitType
- mutate(Genotype) -> Genotype
- crossover(Genotype, Genotype) -> Genotype
