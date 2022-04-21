# Stormwater-Management-Model

## Version 6

### Modules

#### Input/Output
* Read from input file (.inp or .sqlite/.swmm)
* Read from custom external sources (REST api, GIS geodatabase, etc.) via extension module

#### Generation
* Generate runoff
* Generate external flows
* Generate pollutants
* Generate custom constituents via extension module
* Override internal generation methods via plugin module (e.g. TR-55 or custom runoff equation)

#### Routing
* Route flow through network
* Route pollutants through network
* Route custom constituents via extension module
* Override internal routing methods via plugin module (e.g. custom dynwave method)

#### Reporting
* Report errors and warnings
* Report simulation results
* Post-processing to report statistics (min/max/avg)

