(Important bits for contributing are here for now, more information soontm)

To build the Arcadia-Spigot project, simply type `mvn clean package` in the command line. Please note in order to properly build the project, you need UltraCosmetics installed as a maven dependency. Simply download the latest version, and run:

`mvn install:install-file -Dfile=<LOCATION OF ULTRACOSMETICS JAR FILE> -DgroupId=be.isach -DartifactId=ultracosmetics -Dversion=1.0 -Dpackaging=jar`