Welcome to the klgp wiki!

# Evolving predictive model

This system is composed of three kinds of objects; types, environments and functions. The most important are outlined below.

## Types 
* **EAType** 
 * Defines the flow of evolutionary algorithm 
* **PopType**
 * Defines structure for storing current set of individuals, and selecting individuals for mutation/crossover
* **Genotype**
 * Defines encoding of an individual
* **Phenotype**
 * Defines the 'behavior' of an individual
* **FitType**
 * Defines the fitness of an individual (likely 1 or more floating point numbers, depending on # of objectives)

## Environments
- **DevelEnv** -- Development environment contains information needed translate genotype to phenotype. If evolving predictive models, the DevelEnv will contain samples on which predictions are made (and possibly additional information).
- **EvalEnv** -- Evaluation environment contains information needed to translate a programs phenotype to genotype. If evolving predictive models, the EvalEnv will contain the ground truth values of the predictions made during development. 

## Functions
* **develop**(Genotype, DevelEnv) -> Phenotype
  * In a basic lgp ea, develop will interpret the genotype as a sequence of instructions, and use these to make predictions about the samples contained in DevelEnv. The phenotype would be the prediction vector, and possibly the length of the program. 
- **evaluate**(Phenotype, EvalEnv) -> FitType
- **mutate**(Genotype) -> Genotype
- **crossover**(Genotype, Genotype) -> Genotype
