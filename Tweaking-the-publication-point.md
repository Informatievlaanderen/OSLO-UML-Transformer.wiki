# Generator Parameters Reference

This document lists all the generator types supported by the OSLO toolchain that can be tweaked by the person running the toolchain. 

## Overview


## Supported Generators

### 1. `rdfgenerator`
#### API documentation
https://github.com/Informatievlaanderen/OSLO-UML-Transformer/tree/main/packages/oslo-generator-rdf-vocabulary#api

#### Example
```JSON
{
    "urlref": "/doc/vocabularium/dummy/ontwerpstandaard/toolchain4",
    ...
    "rdfgenerator": {
        "parameters": "--contentType application/ld+json"
     }
}
```

### 2. webuniversumgenerator
#### API documentation
https://github.com/Informatievlaanderen/OSLO-UML-Transformer/tree/main/packages/oslo-generator-json-webuniversum#api

#### Example
```JSON
{
    "urlref": "/doc/vocabularium/dummy/ontwerpstandaard/toolchain4",
    ...
    "webuniversumgenerator": {
        "parameters": "--applyFiltering false"
     }
}
```

### 3. htmlgenerator
#### API documentation
https://github.com/Informatievlaanderen/OSLO-UML-Transformer/tree/main/packages/oslo-generator-html#api

#### Example
```JSON
{
    "urlref": "/doc/vocabularium/dummy/ontwerpstandaard/toolchain4",
    ...
    "htmlgenerator": {
        "parameters": "--specificationName MyVocabulary"
     }
}
```

### 4. respecgenerator
#### API documentation
https://github.com/Informatievlaanderen/OSLO-UML-Transformer/tree/main/packages/oslo-generator-respec-html#api

#### Example
```JSON
{
    "urlref": "/doc/vocabularium/dummy/ontwerpstandaard/toolchain4",
    ...
    "respecgenerator": {
        "parameters": "--specificationName MyVocabulary"
     }
}
```

### 5. contextgenerator
#### API documentation
https://github.com/Informatievlaanderen/OSLO-UML-Transformer/blob/main/packages/oslo-generator-jsonld-context/README.md#api

#### Example
```JSON
{
    "urlref": "/doc/vocabularium/dummy/ontwerpstandaard/toolchain4",
    ...
    "contextgenerator": {
        "parameters": "--addDomainPrefix false"
     }
}
```

### 6. shaclgenerator
#### API documentation
https://github.com/Informatievlaanderen/OSLO-UML-Transformer/blob/main/packages/oslo-generator-shacl-template/README.md#api

#### Example
```JSON
{
    "urlref": "/doc/vocabularium/dummy/ontwerpstandaard/toolchain4",
    ...
    "shaclgenerator": {
        "parameters": "--mode individual --constraint nodeKind"
     }
}
```

### 7. swaggergenerator
#### API documentation
https://github.com/Informatievlaanderen/OSLO-UML-Transformer/blob/main/packages/oslo-generator-swagger/README.md#api

#### Example
```JSON
{
    "urlref": "/doc/vocabularium/dummy/ontwerpstandaard/toolchain4",
    ...
    "swaggergenerator": {
        "parameters": "--baseURL https://vlaanderen.be"
     }
}
```