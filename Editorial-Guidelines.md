## Quick validation

In the new OSLOthema-repositories, there will be a "Github Action" available that you can run to convert you `.eap` file into a `OSLO-jsonld`. This is usually the step that will contain the most errors, compared to the latter steps. It could be useful to validate this step first, prior to validating the whole toolchain process to speed things up. If the Github action is not available for your thema-repository, please contact oslo-support@vlaanderen.be to enable it. The video below shows how you can run the validator directly from the browser without having to install any other software.

https://www.loom.com/share/ca50152d6a6944dc971fe707828fabeb

## FAQ

### I noticed that a branch called `master-node-toolchain` already exists for the thema-repository?
The `master-node-toolchain` branch is branch that the technical team of OSLO used to validate some models, mostly models that existed in production. The technical errors are already taken care of in that branch. **IF** the repository hasn't had any changes to the `.eap` file in the main/master branch, you should use this branch as a starting point to validate the model in the toolchain. If there are more recent changes in the main/master branch, it's advised to use the main/master branch to not lose any semantic changes inside the `.eap` file that might have happened. Merging the two branches can be possible, but there is no guarantee that you'll get all changes correctly. 

Once your model has been fully validated, the branch `master-node-toolchain` can be deleted from the thema-repository since they're no longe relevant.

### My run in the toolchain has failed, what can I do?
> There are multiple things you can do whenever your run fails:
* Check the CircleCI script. All the steps will be run through CircleCI. If one of the steps were to fail, CircleCI will show a red cross indicating the failure. It will also say at which step the transformation process failed. Click on the failed step to see what went wrong.
* If the CircleCI isn't helpful, you can also check the generated reports in the `/report` directory of the `generated` repository on Github. This directory will contain the reports of all the different steps of the toolchain and its generated log files. Check to see what went wrong in the reports for the failed step. 

### Not all my classes are shown in the generated HTML?

> During the process, we apply some filtering to the classes that are shown and which ones aren't. The classes we show are different between the application profile and a vocabulary:
#### AP
**Entities**
* All classes are shown

#### VOC
**Entities**
* Classes with scope `https://data.vlaanderen.be/id/concept/scope/InPublicationEnvironment`, `https://data.vlaanderen.be/id/concept/scope/InPackage`. Classes with another scope, for example `https://data.vlaanderen.be/id/concept/scope/External` are not shown by default. 

### I want to have an overview of all classes?

> It's possible to disable the filtering we apply, as mentioned above. In order to do so, you can disable the filtering in the publication point. When doing so, all classes will be shown in the generated HTML. 

```json
  {
    "urlref": "/doc/applicatieprofiel/kindfiche/ontwerpstandaard/2024-06-03",
    "repository": "https://github.com/Informatievlaanderen/OSLOthema-kindFiche",
    "webuniversumgenerator": {
      "parameters": "--applyFiltering false"
    },
    "dummy": "022"
  },
```

### Not all my datatypes are shown in the generated HTML?
> During the process, we apply some filtering to the datatypes that are shown and which ones aren't. The datatypes we show are:
* All datatypes with a defined `scope`. If a scope is set, the item will be present in the generated HTML. The allowed scopes are defined [here](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/blob/main/packages/oslo-core/lib/enums/Scope.ts).

### I want to have an overview of all datatypes?

> Disable the `applyFiltering` flag in the publication point as described [here](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/wiki/Editorial-Guidelines/_edit#i-want-to-have-an-overview-of-all-classes)


### My generated RDF output has some issues?
> Currently, it is possible that the generated RDF won't always be generated correctly. It is a known issue that association classes have an issue with them when trying to generate an RDF file for them. This however won't always be the case and it's adviced to validate the generated report for any potential errors. The screenshot below is an example of the errors logged by the `rdf-generator`.
<img width="701" alt="Screenshot 2024-11-07 at 13 58 42" src="https://github.com/user-attachments/assets/faf26eb4-d27c-4fef-9b42-2ff4577c833c">



### I'm trying to run my changes from the master branch in my thema-repository, but the toolchain fails?
> From toolchain 4.x and onwards, there will be a strict rule on certain environments (such as production) where we expect there to be a branchtag available at all times. The screenshot below shows what is logged in the report if a branch is used.

<img width="563" alt="Screenshot 2024-11-07 at 13 59 17" src="https://github.com/user-attachments/assets/cfee722a-8d75-4a27-856f-c4d3237d7486">

### I want to use a commit SHA to publish my changes instead of a branch or a tag. How can I do this?
You can find the full commit id when going to the detail page of a commit. The video belows demonstrates how you can find this one directly on Github.

https://www.loom.com/share/4b8d1f9f89cc4ea69c0c5dbab041ac06

### My generator (HTML, SHACL, webuniversum,...) has failed
As the name implies the whole process is a chain of actions. If one of the first steps fails, for example the uml-converter, it's almost guaranteed 
that the generators will fail as well, since these require the uml-converter output to exist. Depending on the strictness of the toolchain, it could happen the the process does not get interrupted when the uml-converter generator fails. It is recommended to also check the generated reports for each of the generators as these files will contain any remaining errors if they exist.
The image below shows a report file for the `@oslo-flanders/json-webuniversum-generator`
![Screenshot 2024-11-19 at 09 48 47](https://github.com/user-attachments/assets/af314b39-bbcc-40e9-8039-d822600b7030)

### My HTML from OSLO-toolchain 3 contains less entities than the one generated from OSLO-toolchain 4?
> There are some differences between the generated output from OSLO-toolchain 3.x versus the one generated from OSLO-toolchain 4.x. A known example is that some entities referring to `skos:concept` are not shown in the generated output of OSLO-toolchain 3.x but are shown in the generated output of OSLO-toolchain 4.x. The general rule of thumb is to decide whether the extra generated entities are causing an issue for the output and make a decision on if changes are required or not. 


## Common Toolchain Errors

### `error: Unable to find the definition for property urn:oslo-toolchain:fe2e4fe185ee403591eeb5ada852fe8a90757e9fa712968bcc2bd52b885dbb80.` 

#### Description
This is a very generic error that can be shown in multiple steps of the toolchain. It means that the generator was unable to definition of a certain property out of the model. Typically this can happen when trying to run the toolchain for a model in a different language, but can also happen in the Dutch variant. 

#### Fix
You can use the given `urn` to look in the `jsonld` to see which property/class the toolchain is complaining for. Once you used the `urn` to find the conflicting class/property, fix it in the model itself.

> I'm dealing with an association class that doesn't normally have a `definition` tag in EA?

This is something that can happen when dealing with association classes. To support this, we've added support for a new tag in EA. These are
* `source-definition-nl`
* `target-definition-nl`

if you add these tags to both the source and target respectively, the value of these tags will be treated just like the regular `definition-nl` would have been. Below is an example of how this has been done for an association class.
<img width="802" alt="Screenshot 2024-12-18 at 18 59 04" src="https://github.com/user-attachments/assets/a53f5b0d-ce0b-4d66-943f-b8ce2eabb7fe" />

### Error: Unable to find the association class object for connector with path Model:SSN/SOSA:Observatie:(Observatie -> Observatie).

#### Description
The converter tries to link a connector to a specific class object, but the object can not be found inside the model. In this case, an association class.

#### Fix
Make sure that the association class is present inside the model. In the past, this error has occurred when the wrong connector type (association class) was used inside EA in stead of the required connector (association) to define a self-relation.

### `[AttributeConverterHandler]: Unable to get the URI for the range of attribute`

#### Description
The converter creates a URI registry for every element, attribute, … in the model. When creating the quads the URI for the range is queried, but when setting a non-existing range, there is no URI. This will be a common issue in the toolchain 4.0.

#### Fix

Make sure the range is set to an element that is present in the model or add it to the model. If there is already a type defined on an object that should be present in the model, try reselecting that type. The video below demonstrates how you can do this.

https://www.loom.com/share/0496c47d9bab43a9a885f3b1af1f53f2

### `TypeError [ERR_INVALID_URL]: Invalid URL`

#### Description

When assigning URIs, an object of type URL is created and this expects the value to be a valid URL. So when an uri tag that does not contain a valid URL (e.g. TODO) is set, this error is thrown.

#### Fix
1. When the correct URI is known, add it with a correct `uri`
 tag
2. However, if the attribute or class does not appear in the target diagram, delete it from the model

### `[AttributeConverterHandler]: Package tag was defined, but unable to find a related package object for attribute`

#### Description
It is possible to set a `package` tag on an attribute, but it must be the name of a package that is present within the model. This error is thrown when the value refers to a package that is not defined within the model

#### Fix
If there is no uri tag, decide which `package` tag should be set

### `[AttributeConverterHandler]: Unable to find domain object for attribute with EA guid`

#### Description
This error can be thrown for multiple reasons

1. Domain element is not defined in the model
2. Domain element is defined in the model, but has an ignore tag. This can be higher in the model tree or in a different package. Make sure to follow the path that's given when this log occurs. For example: Model:Domain Model:OSLO-Sonderingen:CPT:nulpunt.
3. If the element refers to another package that's not relevant for your model, feel free to delete the element from the `.eap` file. 

**Note**: this error is often thrown for elements that are included in the model, but not on the diagram. The converter extracts everything, filters objects with an ignore tag and then assigns URIs to all the remaining elements. It is often the case that the element for which the error is thrown is not relevant for the diagram. An action item will be created to discuss this

#### Fix

1. Define the element
2. If an ignore tag is set, an element is not processed by the converter at all, so set the domain to an element that is defined and not ignored or set the ignore tag to false / delete the tag.

### `[ConnectorConverterHandler]: Can not determine the correct base URI for connector (toegekendDoor) and the fallback URI (http://todo.com/) will be assigned.`

#### Description
This is an error that can occur when there is a connector between an imported entity from another model and an entity from the current active model. If the URI is not hardcoded on the connector itself, the toolchain will try and generate a URI for the connector, but because we're connecting two entities from different packages, it does not know which package to use where. 

<img width="314" alt="Screenshot 2025-03-03 at 10 14 08" src="https://github.com/user-attachments/assets/d365a74c-c598-4362-92a7-4ee0428a793b" />

#### Fix
Set a `package` tag to the conflicting connector containing the name of the package the connector belongs to. 

<img width="375" alt="Screenshot 2025-03-03 at 10 23 55" src="https://github.com/user-attachments/assets/5371b57d-5982-4c2a-a0c8-9ca2e3631ef1" />

It's probably also possible to set a hardcoded URI to this connector, but that has some drawbacks in regards to reusability and flexibility. 

### `UML model does not contain a diagram with name XXX`

#### Description
If the converter can’t find the diagram, it throw this error. 

#### Fix
Make sure that the name of the diagram is set in the config file of the thema-repository and that the said diagram exists in the model.

### `error: No range found for attribute urn:oslo-toolchain:1dd9bb236c6852c1102b2d79022cba32ec08dbd18ab8ade1840fc050415954a4`

#### Description
This is an error that can occur in the generators, such as `context-generator`, `shacl-generator`,... This means that there is no `range` found in the extracted `jsonld` from the `uml-extractor`. 

#### Fix
There are multiple possibilities for this error. 
* Make sure there is a range defined in Enterprise Architect for this specific element. If there isn't one, add one. You can check which element is causing the issue by clicking on the link inside the `report` file on Github. 
* If there is a range defined, make sure that there are no `ignore` tags set to `True` or `true` for the range it's referring to. Entities with `ignore` set to true won't be picked up in the UML-extractor step. 

### `error: No label found for domain urn:oslo-toolchain:441dcaaa603009db05330085069a3c6eb81324b27eb04e36f1dc604fd10e4568`

#### Description  
This is an error that can occur in the generators, such as `context-generator`, `shacl-generator`,... This means that there is no `label` found in the extracted `jsonld` from the `uml-extractor`.

#### Fix
There are multiple possibilites for this error.
* Make sure there is a label defined in Enterprise Architect for this specific element. If there isn't one, add one.You can check which element is causing the issue by clicking on the link inside the `report` file on Github.
* This one can happen more often when generating in different languages. If you're generating for an English variant, make sure there also is an English label defined in Enterprise Architect. 

### `error: Found urn:oslo-toolchain:35d9a74c3040342eba0358d9c5c24d26a8af4f88e884e01344ad0259156dc95c in duplicates, meaning "Activiteit" is used multiple times as label.`

#### Description
This is an error that can occur in the generators, such as the `context-generator`. This means that there are multiple labels with the same name. The `URI` linked to the label can be different. 

#### Fix
There are multiple possibilities for this error.
* **If** this a standard that's actively being developed, consider renaming one of the conflicting labels to a different name to avoid any overlap between them.
* If one of the conflicting label is present in one of the other packages within EA but is not actively being used in the chosen diagram, consider removing this element from one of the other packages. 
* If all conflicting labels are active on the current diagram and can't be renamed, consider adding extra parantheses after the name of the label referring to the package it's originating from. For example "Activiteit (Omgevingsvergunning)" or "Activiteit (Annotaties)". 

### `Unable to find the assigned URI for internal class XXX which acts as a parent.`

#### Description
This happens during the webuniversum-generator step. There is parent class associated with an element in EA but the referenced internal parent class was not found in the extracted information. 

#### Fix
Delete the `parentURI` tag from the element if the the parent element is not relevant or make sure the element which is being referred to is present in the diagram.

### ``

#### Description

The SHACL validator handles redefines and subsets, some EAP files contain them (in any package, not just the used classes on the diagram). If the redefine/subset link between attributes or classes is broken, this error appears.

#### Fix

Repair used redefines/subsets or remove them if they are in an unused package.

```
SELECT * FROM ((t_object p
INNER JOIN t_attribute a ON p.Object_ID = a.Object_ID)
INNER JOIN t_xref x ON x.Client = a.EA_Guid)
where x.Behavior ="redefinedProperty"
```

## Common Toolchain warnings

### `warn: Unable to find the assigned URI for class XXXX which acts as a parent.`

#### Description
There is a parent class associated with an element in EA but the referenced parent class was not found in the extracted data from EA. 

#### Fix
Delete the `parentURI` tag from the element if the the parent element is not relevant or make sure the element which is being referred to is present in the diagram. 

### Unable to find the assigned URI for external class XXX which acts as a parent. Using original URI as fallback.

#### Description
This happens during the webuniversum-generator step. When an element has a specific parent entity linked to it, the webuniversum will try to link this specific element to that parent. In this case, it's an external class, which is not present inside the spec itself, but instead inside the external namespace. The HTML page will link to the external class in this case.

#### Fix
This is not a problem, as long as it was a choice by the editor. If the element should link to a parent class within the specification, you might need to validate the assignedURI of the parent.

## Common Toolchain info

### `info: Connector Model:Domain Model:OSLO²_vocabularium:OSLO-Generiek:VersieVolgensGeldigeTijd:(VersieVolgensGeldigeTijd -> Versie) is not an association with a source role. Ignoring this connector.`

#### Description
This is an information log that is shown when the toolchain is trying to convert all the connectors inside the requested model and notices that one of the connectors does not have a role associated with it. 

#### Fix
Analyse if the connector is one that should be present in the output or not. If it shouldn't be, you can ignore this information log since it's not relevant for your model. If it should have been handled, make sure to add a role to the connector.

### `info: [ConnectorConverterHandler]: Ignoring hidden connector (Model:Domain Model:OSLO²_vocabularium:OSLO-Organisatie:Organisatie:(Organisatie -> Object))`

#### Description
This is an information log that is shown whenever a connector is set to hidden in Enterprise Architect. A hidden connector is not visible on the diagram but does still exist inside the EA database, which means that it does get exported when running the toolchain. However, as the log indicates, the connector gets skipped. 

#### Fix
If you expected the connector to be present in the generated output, make sure to unhide this connector. If it's no longer set to `hidden` the connector will be converted and be present inside the generated output.

### `warn: [SwaggerGenerationService]: Schema already exists for the label Locatieaanduidingtype and will be overwritten.`

#### Description
This is a warning that gets thrown during the swagger generation service. It means that the there are multiple classes or datatypes that use the same label, causing an overlap in the schema generation of swagger. 

#### Fix
Make sure there is no overlap in naming of the labels or make sure that this is indeed expected/wanted behaviour
