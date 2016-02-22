# Main configuration file

The main configuration file is a file with the suffix `.props`. The content consists of three lines, and may look something like:

    owl=http://www.bioassayontology.org/bao/bao_complete.owl
    iris=bao.iris
    slimmed=http://purl.enanomapper.org/onto/external/bao-slim.owl

## Source ontology file

The `owl=` line indicates where the OWL file of the ontology to be slimmed is located. It is exactly this OWL file that is downloaded, loaded by the OWLAPI-based Slimmer utility, and slimmed.

## Specifying the configuration

The `iris=` line indicates the configuration file is found locally which defines which IRIs are to be included and excluded in the slimmed version of the ontology. The syntax of the `.iris` file is discussed below.

## The slimmed ontology file

The `slimmer=` line specifies the file name under which the resulting slimmed ontology is saved. It is this file that is to be imported by the main eNanoMapper OWL file (with `owl:import`).

# Specifying the content of the slimmed OWL ontology

The `.iris` file ...