In Flanders, OSLO's task is to increase interoperability on a semantic and technical level. To achieve this, OSLO develops data standards that build on the principles of Linked Data, but are modeled in UML diagrams in Enterprise Architect. The editors of the OSLO team adhere to [modeling rules](https://github.com/Informatievlaanderen/OSLO-handleiding/blob/master/Modellering/OSLO-Modelleringsregels.pdf) when developing the UML diagrams.

In order not to exclude editors who use other programs and modelling rules from using the OSLO UML Transformer, we have defined a data model, called OSLO JSON-LD, that must be used by the tools of the OSLO UML Transformer. We expect that whenever a new converter is written, the RDF output of the converter complies with the data model to ensure it can be used by the artefacts generators, that expect a compliant RDF file as input.

## The data model

Below is a first version of the data model, to which URIs still need to be added. A more detailed explanation will be added later.

![OSLO JSON-LD](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/blob/main/documentation/oslo-toolchain-data-model-1.png)


