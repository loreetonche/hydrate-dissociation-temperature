# Hydrate Dissociation Temperature Determination

## Overview

Python-based engineering tool developed to estimate hydrate dissociation temperature for hydrocarbon mixtures under specified pressure and composition conditions.

## Engineering Application

The program evaluates the hydrate dissociation temperature for a user-defined gas mixture through an iterative calculation method.

Users can define:

- Number of components in the mixture
- Mole fraction of each component
- Operating pressure
- Initial temperature estimate
- Number of pressure-temperature points to evaluate

## Methodology

The program:

1. Receives the composition and mole fractions of the gas mixture.
2. Accepts pressure and temperature inputs in different units.
3. Converts pressure and temperature values to the required calculation units.
4. Calculates component-specific polynomial values using predefined constants.
5. Evaluates the convergence criterion for the mixture.
6. Iteratively adjusts temperature until the dissociation condition is reached.
7. Returns the estimated hydrate dissociation temperature for each pressure condition.

## Technologies

- Python
- Mathematical modeling
- Iterative numerical methods
- Data processing

## Output

The program returns pressure-temperature pairs corresponding to the estimated hydrate dissociation conditions for the specified gas mixture.

## Project Context

Academic project developed at Universidad Nacional Autónoma de México (UNAM) in 2021 as part of coursework related to petroleum engineering and phase behavior.

## Disclaimer

This project was developed for academic purposes. The methodology and correlations are based on the assumptions and component-specific constants implemented in the original academic model
