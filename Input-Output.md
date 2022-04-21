# Input/Output Module

Goal is to build a simulation from an external file or datasource; either a SWMM5 input file (.inp), the new default SQLite database format (.swmm), or any another format that can describe the variables needed to perform a simulation. 

SWMM6 will have a SQLite3 virtual table implementation to read SWMM5 input files and use them natively as if from a database, but the new SQLite database will be the default. 

Input/Output will be responsible for the following tasks:
* Defining a Generator type (flow, pollutant, etc.)
* Define an Area type (subcatchment, LID, etc.)
* Define a Node/Link type (junction, storage, outfall, divider, etc.)
* Define an external object type (Rain gauge, external flow source, table format, etc.)
* Define a Router (kynwave, dynwave, treatment, etc.)
* Iterating through datasource to create objects of the defined type 