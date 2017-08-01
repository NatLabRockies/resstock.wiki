Developer documentation is intended for software developers and/or building energy analysts that want to modify or extend the capabilities of ResStock.

 * [Repository File Structure](#repository-file-structure)
 * [Housing Characteristics](#housing-characteristics)
 * [New Parameters/Technologies](#new-parameterstechnologies)

## Repository File Structure

TODO

## Housing Characteristics

There is a tab-separated-value file (.tsv) for each building component. Each file has _dependency_ columns (labeled “Dependency=___”) and _option_ columns (labeled “Option=___”). Each row contains a distribution of probability values for the discrete building component options. Each row is for a different combination of dependency characteristics. The probability values for each row sum to 1.0.

## New Parameters/Technologies

TODO