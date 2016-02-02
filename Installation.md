# Installation

Documentation on setup and configuration moved [here](https://github.com/fraunhoferfokus/particity/tree/master/docs).

## Build (optional):

If for some reason you are required to build from the sources, run the following in PARTICITY_SUITE:

    mvn clean package

The resulting binaries can be found as WARs in the various submodules at PARTICITY_SUITE/module/target
To additionally build the site documentation, do 

    mvn jxr:jxr site site:stage


with the results at PARTICITY_SUITE/target/staging