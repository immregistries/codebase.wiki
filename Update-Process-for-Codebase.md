# Overview
The codebase project holds xml files of various codesets.  When the CDC releases updates to the coded values, the xml files need to reflect those updates.

# Initial setup
* Clone the codebase project, and the codebase-util project into the same working directory
* navigate into the codebase-util project and build an executable jar:

`mvn package`

A jar should be built into the target directory.

# Update Steps
Navigate to the codebase project's cdc-source directory.

`cd cdc-source`

Download the latest files using the script

`./update_from_cdc.sh`

Navigate to the codebase-util project and run the jar.

`java -jar ./target/ois-dqa-codebase-util-1.0.0-SNAPSHOT.jar`

This should have updated files in the base/sets according to the changes downloaded in cdc-source.  Form these changes up into a new branch and submit a Pull Request.