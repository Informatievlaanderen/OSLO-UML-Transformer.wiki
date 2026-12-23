# 2026

> A Diataxis-styled overview of all additions, improvements, and fixes delivered in 2026.

---

## Pull requests at a glance

All pull requests merged in 2026, plus meaningful direct commits to the main branch, ordered chronologically by month. Click a link in the Detail column for more information.

### January

| PR / Commit | Title | Detail |
|---|---|---|
| [#187](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/187) | SHACL Inheritance support | [Generators > SHACL inheritance](#shacl-inheritance) |
| [#190](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/190) | Add K28 test case for associations | [Tests > Association test case](#association-test-case) |
| [#198](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/198) | SPARQL Generator | [Generators > SPARQL generator](#sparql-generator) |
| [#202](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/202) | Relax enum validation for @type | [Generators > Swagger enum validation](#swagger-enum-validation) |
| [#204](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/204) | Add support for areStoresEqual method | [Core > Store equality](#store-equality) |
| [`6f8cef0`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/6f8cef0c1939c600545de7ceae8678cc11bed8da) | RML template generator initial work | [Generators > RML template generator](#rml-template-generator) |

### February

| PR / Commit | Title | Detail |
|---|---|---|
| [`72f443a`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/72f443ad671f1e478c7f272869f76ed2ad7c04a7) | Swagger generator refactoring groundwork | [Generators > Swagger refactoring groundwork](#swagger-refactoring-groundwork) |
| [`e33a1bf`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/e33a1bf197b70fd6076b6d5278a63f895bcbf5f3) | RML generator: join support, reference types, term types | [Generators > RML join and reference support](#rml-join-and-reference-support) |
| [`e12a18b`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/e12a18bbf73c54c5aa29a7fa959c8463b4ef2ce5) | Converter: connector and cardinality fixes | [Core > Connector and cardinality fixes](#connector-and-cardinality-fixes) |
| [`7883d13`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/7883d137c0adc9887da72000b6a1a28b7a94064e) | Core: DataTypes exposure and OutputFormat extensions | [Core > DataTypes exposure and OutputFormat](#datatypes-exposure-and-outputformat) |
| [`55ef319`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/55ef31999a075a90fc03c175c0d9f5eb0b88a3e1) | Core: prefix.cc caching and findAllAttributes expansion | [Core > Prefix caching and attribute expansion](#prefix-caching-and-attribute-expansion) |
| [#210](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/210) | Centralised yargs argument parsing | [Core > Centralised yargs instance](#centralised-yargs-instance) |

### March

| PR / Commit | Title | Detail |
|---|---|---|
| [`1b301fa`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/1b301fac609f6534dd7de3d917b94a7ce10e5e6d) | Markdown generator introduced | [Generators > Markdown generator](#markdown-generator) |
| [`f8affc9`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/f8affc960e2d2a0aeb97bbd9137ce78ab15e215f) | Abstract class and root class groundwork | [Core > Abstract and root class groundwork](#abstract-and-root-class-groundwork) |
| [`9672f36`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/9672f360fae81e04a8d70ff5ddb4028afc4ff6c6) | `generate.sh` local run script added | [Tutorials > generate.sh](#running-the-toolchain-locally-with-generatesh) |
| [`29ae43c`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/29ae43c69649ed7dcc01842b9e5f3ba0ef177e1d) | Swagger: scoped context support | [Generators > Swagger scoped context](#swagger-scoped-context) |
| [`aac25f5`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/aac25f5690accab6bc57e047b82a9cd837a5cea8) | Code cleanup and Swagger type renaming | [Core > Code cleanup and type renaming](#code-cleanup-and-type-renaming) |
| [`48bcc23`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/48bcc2348d94f92090abcf32e52ade4c1de96966) | Default namespaces for dcatapvl | [Core > Default namespaces for dcatapvl](#default-namespaces-for-dcatapvl) |
| [`fadd29f`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/fadd29fc4d5b8e7363b6a5f927aa6d775a22223b) | Core: filter duplicate attributes from parent | [Core > Filter duplicate attributes](#filter-duplicate-attributes) |
| [#211](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/211) | Cleanup of code (readability) | [Core > Code cleanup](#code-cleanup) |
| [#215](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/215) | Cleanup of code (readability) | [Core > Code cleanup](#code-cleanup) |

### April

| PR / Commit | Title | Detail |
|---|---|---|
| [`9d1d103`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/9d1d1035f934b3d64ce09e7947c297d45e321e7d) | Mermaid diagram generation added to toolchain | [Tutorials > Mermaid diagrams](#creating-mermaid-diagrams) |
| [`bb88807`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/bb888073c7e549290e081abdd074973d6f674c78) | `generate.sh` improvements (validator, local directory) | [Tutorials > generate.sh improvements](#generatesh-improvements) |
| [`3480394`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/3480394d045d0b2fea2607611ef11c92754fac0d) | baseURI parameter for generators | [Core > baseURI parameter](#baseuri-parameter) |
| [`52a7f31`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/52a7f312c0245239c996fa62eee2101ba9e8c132) | Overview image for documentation | [Core > Overview image](#overview-image) |
| [#207](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/207) | Fix OutputHandlerService test | [Generators > SHACL output handler test](#shacl-output-handler-test) |
| [#219](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/219) | JSON-LD context inheritance | [Core > Context inheritance](#context-inheritance) |
| [#224](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/224) | Improve redefine logging | [Generators > SHACL redefine logging](#shacl-redefine-logging) |
| [#225](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/225) | Fix logs (SHACL) | [Generators > SHACL log fixes](#shacl-log-fixes) |
| [#226](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/226) | Another log fix (SHACL) | [Generators > SHACL log fixes](#shacl-log-fixes) |
| [#227](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/227) | Add new URIs based on ThermAI | [Whitelist > ThermAI URIs](#thermai-uris) |
| [#228](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/228) | Add isAbstractClass and isRootClass flags | [Core > Abstract and root classes](#abstract-and-root-classes) |
| [#229](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/229) | Fix URIs Belgif and data.vlaanderen.be | [Whitelist > URI fixes](#uri-fixes) |
| [`b5aad5b`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/b5aad5b1711ad042ae1b5b48deea90be85010908) | geonames ontology added to whitelist | [Whitelist > geonames](#geonames) |
| [#232](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/232) | Fix root and abstract class propagation | [Core > Abstract and root class propagation](#abstract-and-root-class-propagation) |
| [#233](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/233) | Toolchain fixes (circular dep, DataTypes) | [Core > Toolchain fixes](#toolchain-fixes) |

### May

| PR / Commit | Title | Detail |
|---|---|---|
| [`0ae3557`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/0ae3557edbd2eea360fe16457078f794a24657f0) | BOM flag support from UTF-8 | [Core > BOM flag support](#bom-flag-support) |
| [ESCO model URI](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/67353f1) | ESCO model URI added to whitelist | [Whitelist > ESCO URI](#esco-uri) |
| [#212](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/212) | Swagger configurability | [Generators > Swagger configurability](#swagger-configurability) |
| [#237](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/237) | Don't warn about missing description for primitives | [Core > Missing description warning](#missing-description-warning) |
| [#243](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/243) | Fix SHACL wrong datatype | [Generators > SHACL wrong datatype](#shacl-wrong-datatype) |

### June

| PR / Commit | Title | Detail |
|---|---|---|
| [`99b0743`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/99b0743ab5afc7706bc093c32b380c973aaf8af9) | String extraction to typed constants | [Core > Typed constants](#typed-constants) |
| [`63d6d35`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/63d6d35e34dcc669b9521beb39d5e7cd5a2a3eb1) | geodcat-ap-vl namespaces added | [Whitelist > geodcat-ap-vl](#geodcat-ap-vl) |
| [`480437d`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/480437d7bae3bd47cb47e102f99610bc9f48f80c) | SHACL template generator: use toPascalCase from core | [Generators > SHACL toPascalCase](#shacl-topascalcase) |
| [#244](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/244) | Dependency upgrades (Node 22+) | [Core > Dependency upgrades](#dependency-upgrades) |
| [#245](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/245) | Husky for conventional commits | [Validation > Conventional commits](#conventional-commits) |
| [#246](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/246) | Enumerations as Shape in SHACL | [Generators > Enumerations as Shape](#enumerations-as-shape) |
| [#248](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/248) | Improve error message | [Validation > Improved error messages](#improved-error-messages) |
| [#250](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/250) | Filter assignedURIs by voc | [Validation > Filter assigned URIs](#filter-assigned-uris) |
| [#251](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/251) | Validator fixes | [Validation > Validator fixes](#validator-fixes) |
| [#252](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/252) | Do not enforce type for skos:Concept | [Generators > SKOS concept type enforcement](#skos-concept-type-enforcement) |
| [#253](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/253) | Swagger excludeClasses / excludeProperties | [Generators > Exclude classes and properties](#exclude-classes-and-properties) |

### July

| PR / Commit | Title | Detail |
|---|---|---|
| [`b983fde`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/b983fde823f957f2589363b924f4e62c869102ff) | saref4watr added to whitelist | [Whitelist > saref4watr](#saref4watr) |
| [`fb3b98c`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/fb3b98c487724f112f82b4f4c952e93d2b2ac899) | DPV added to whitelist | [Whitelist > DPV](#dpv) |
| [`e962573`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/e9625737c0b1dd78822d796d6f09c35989197aeb) | URN logging improvement in jsonld-validation | [Validation > URN logging](#urn-logging) |
| [#258](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/258) | XSD language support | [Generators > XSD language type](#xsd-language-type) |
| [#260](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/260) | Exclude enums from class schemas | [Generators > Exclude enums from schemas](#exclude-enums-from-schemas) |
| [#262](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/262) | Abbreviation checker | [Validation > Abbreviation checker](#abbreviation-checker) |
| [#263](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/263) | Fix --language option in validator | [Validation > Language option fix](#language-option-fix) |

### August

| PR / Commit | Title | Detail |
|---|---|---|
| [`c8cd952`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/c8cd95297214a3882a4ad83fafc71f1475db6372) | primaryLanguage flag for asset generation | [Generators > Primary language flag](#primary-language-flag) |
| [`b50b802`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/b50b80294472f6264b9dd8969618c308f734181d) | Expanded JSON-LD mode CLI parameters | [Generators > Expanded JSON-LD mode](#expanded-json-ld-mode) |
| [#270](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/270) | Swagger YAML support | [Generators > Swagger YAML output](#swagger-yaml-output) |
| [#271](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/271) | Add @type for Literals | [Generators > Literal type in Swagger](#literal-type-in-swagger) |
| [#272](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/272) | Separate properties into own components | [Generators > Separate property components](#separate-property-components) |
| [#275](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/275) | SHACL excludeProperties / excludeClasses | [Generators > SHACL exclude flags](#shacl-exclude-flags) |
| [#276](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/276) | Swagger disableLinks option | [Generators > Swagger disable links](#swagger-disable-links) |
| [#277](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/277) | JSON-LD compact mode for primitives | [Generators > Compact mode](#compact-mode) |
| [#278](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/278) | ProblemDetail rename + placeholder | [Generators > ProblemDetail support](#problemdetail-support) |
| [#279](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/279) | Skip abstract classes in endpoints | [Generators > Skip abstract classes](#skip-abstract-classes) |
| [#280](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/280) | labelWhitelist flag | [Generators > Label whitelist](#label-whitelist) |
| [#281](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/281) | SHACL quick wins for KG | [Generators > Knowledge Graph improvements](#knowledge-graph-improvements) |

### September

| PR / Commit | Title | Detail |
|---|---|---|
| [`609f51d`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/609f51ddbcd9d3110c23af766de0d002256b417d) | xsd:gDay primitive datatype | [Core > gDay datatype](#gday-datatype) |
| [`df40c54`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/df40c542ca5e384ffdd8d17e873d9df17afb4231) | purl.eu/ns/mobility/ namespace added | [Whitelist > Mobility namespace](#mobility-namespace) |
| [#282](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/282) | Remove mandatory class for codelists | [Generators > Codelist SHACL fix](#codelist-shacl-fix) |
| [#287](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/287) | Embedded variant of swagger-generator | [Generators > Embedded Swagger variant](#embedded-swagger-variant) |

### October

| PR / Commit | Title | Detail |
|---|---|---|
| [`b8d2780`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/b8d2780848b0ac09744cfda58fe845a74c99a577) | Translation and language flags on spec level | [Generators > Translation on spec level](#translation-on-spec-level) |
| [`19362b5`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/19362b5918da55199a0ce2855a5a82836f81d183) | int32/int64 datatype fix | [Generators > int32-int64 datatype](#int32-int64-datatype) |
| [`1365972`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/13659726921fd00e256637b78ff37c62a84009b7) | PascalCase for OpenAPI component names | [Generators > PascalCase components](#pascalcase-components) |
| [`9a69fc6`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/9a69fc6a861e53f15bb42ba196644e7a9ddd9bd5) | Multilingual approach improvements | [Generators > Multilingual improvements](#multilingual-improvements) |
| [`84f91e4`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/84f91e4847fdbb26df1f6f4cd474f65b1e9c8f2a) | findAllAttributes unit tests | [Tests > findAllAttributes tests](#findallattributes-tests) |
| [#298](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/298) | Circular reference detection fix | [Generators > Circular reference fix](#circular-reference-fix) |
| [#299](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/299) | Correct types in compact mode | [Generators > Compact mode types](#compact-mode-types) |
| [#300](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/300) | Hidden flag for SKOS concept expansion | [Generators > SKOS concept expansion](#skos-concept-expansion) |

### November

| PR / Commit | Title | Detail |
|---|---|---|
| [`ed323b3`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/ed323b3ad8ff44a1ca81773d804a086400e31571) | CloudEvents added to whitelist | [Whitelist > CloudEvents](#cloudevents) |
| [`e74daa8`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/e74daa8e6a30f20247de8072667c505d7fe14692) | xone subclass support | [Generators > xone subclass support](#xone-subclass-support) |
| [`abf7740`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/abf77409c43c11aa38b4ad627e4377a1ad70d872) | Error boundary for TypeScript build | [Core > TypeScript error boundary](#typescript-error-boundary) |
| [#292](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/292) | Pipeline CI scripting and test suite | [Generators > CI pipeline package](#ci-pipeline-package) |
| [#306](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/306) | Embed ProblemDetail via side diagrams | [Generators > Side diagrams](#side-diagrams) |
| [#308](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/308) | Allow literals without @type | [Generators > Literals without type](#literals-without-type) |
| [#309](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/309) | Add ontologies for AWV | [Whitelist > AWV ontologies](#awv-ontologies) |
| [`eaaceed`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/eaaceed3af1e2abfa6dfbfd00ec85929de52aec9) | FIBO Contracts added to whitelist | [Whitelist > FIBO Contracts](#fibo-contracts) |
| [#310](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/310) | Static asset overrule checker | [Tests > Static asset checker](#static-asset-checker) |
| [#311](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/311) | Nested concept schemes | [Generators > Nested concept schemes](#nested-concept-schemes) |
| [#312](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/312) | Keep skos:Concept shapes with attributes | [Generators > SKOS Concept shape fix](#skos-concept-shape-fix) |

### December

| PR / Commit | Title | Detail |
|---|---|---|
| [`f207b52`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/f207b522b662d5d3b252df1be01cf3179d89a989) | XHTML vocabulary added to whitelist | [Whitelist > XHTML vocabulary](#xhtml-vocabulary) |
| [`20ae7cb`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/20ae7cb3f0eaff836728d602729c3ed6b8398d98) | Linked Art and EDTF added to whitelist | [Whitelist > Linked Art and EDTF](#linked-art-and-edtf) |
| [`2bc9761`](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/commit/2bc97613fc9ef869371e670029332f664532a746) | overviewImageCount metadata flag for pipeline | [Generators > Overview image count](#overview-image-count) |
| [#323](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/323) | Added default to @type pattern | [Generators > Default type pattern](#default-type-pattern) |

---

## Detailed changes

### Generators

#### SHACL inheritance
[PR #187](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/187) -- January

SHACL shapes now respect class inheritance hierarchies. When a class inherits from a parent, the generated SHACL shape includes the parent's constraints. Inheritance was temporarily disabled and re-enabled with explicit aliasing to avoid naming conflicts.

#### RML template generator
Direct commits -- January-February

Initial work on a new `@oslo-flanders/rml-template-generator` package for generating RDF Mapping Language (RML) templates from UML models. Includes prefix handling, variables configuration, OutputHandlerService with prefix support, and refactoring.

#### RML join and reference support
Direct commits -- February

Extended the RML template generator with join support, reference type and term type handling. RmlPredicateObjectMap fields made optional. ReferenceFormulation enum introduced. Recursion fix in OutputHandlerService.

#### SPARQL generator
[PR #198](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/198) -- January

New package `@oslo-flanders/sparql-generator` that generates SPARQL queries from UML models. Includes namespace definitions, prefix handling, and filename configuration.

#### Swagger enum validation
[PR #202](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/202) -- January

Relaxed the enum validation for `@type` in the Swagger generator. Previously strict enum values now allow more flexibility in type definitions.

#### Swagger refactoring groundwork
Direct commits -- February

Major refactoring groundwork for the Swagger generator: `@id` can now be a blank node, unused utils and constants removed, inline references used instead of `$ref`, enums dropped in favour of pattern, ProblemDetail types introduced, `rdfs:Literal` handling, error message improvements, and duplicate required field removal.

#### SHACL output handler test
[PR #207](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/207) -- April

Fixed the `OutputHandlerService` test in the SHACL template generator. Mocking of `fs` needed to be specified above first, and non-mocked functions needed to be passed through.

#### Swagger configurability
[PR #212](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/212) -- May

Major refactoring of the Swagger generator. Swagger components are now separately generated (schemas and links) and can be published on `data.vlaanderen.be`. The Swagger itself is now an example that users can use as a reference to make their own subset endpoints.

#### SHACL redefine logging
[PR #224](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/224) -- April

Improved logging when the SHACL template generator encounters redefined shapes. The log now clearly indicates which shapes are being redefined.

#### SHACL log fixes
[PRs #225](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/225), [#226](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/226) -- April

Fixed log formatting and message clarity in the SHACL template generator. Ensures consistent log output for easier debugging.

#### SHACL wrong datatype
[PR #243](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/243) -- May

Bug fix for the SHACL template generator where a field had the wrong datatype. Ensures generated SHACL shapes use correct datatype assignments.

#### Enumerations as Shape
[PR #246](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/246) -- June

Enumerations are now treated as `Shape` instead of `Property` in the SHACL template generator. This aligns SHACL output with how enumerations are modelled in the OSLO data model.

#### SKOS concept type enforcement
[PR #252](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/252) -- June

The SHACL template generator no longer enforces a `@type` for `skos:Concept` shapes. Concepts are mostly linked and do not require an explicit type.

#### Exclude classes and properties
[PR #253](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/253) -- June

Added `--excludeClasses` and `--excludeProperties` flags to the Swagger generator. Allows filtering out specific classes or properties from the generated OpenAPI specification.

#### SHACL toPascalCase
Direct commit -- June

The SHACL template generator now uses the `toPascalCase` utility from `oslo-core` instead of its own implementation, ensuring consistent naming across generators.

#### XSD language type
[PR #258](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/258) -- July

Added support for `xsd:language` as a primitive type. The XSD language type indicates that a Literal must be a valid language tag following BCP47/ISO639 standards. Support was added in both `oslo-core` and the Swagger generator.

#### Exclude enums from schemas
[PR #260](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/260) -- July

Enums are now excluded from the schema generation for classes in the Swagger generator. Prevents duplicate or conflicting schema definitions.

#### Swagger YAML output
[PR #270](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/270) -- August

The Swagger generator now supports YAML output format alongside JSON. Use the `--format yaml` flag. Also allows multiple formats at the same time.

#### Literal type in Swagger
[PR #271](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/271) -- August

Literals now carry a `@type` in the generated Swagger output. Strings do not get a `@type` and `Literal` types no longer get a `pattern` constraint.

#### Separate property components
[PR #272](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/272) -- August

Properties are now generated as separate OpenAPI components and linked from schemas. This makes the Swagger output more modular and reusable. Can be controlled with `--separateProperties`.

#### SHACL exclude flags
[PR #275](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/275) -- August

Added `--excludeClasses` and `--excludeProperties` flags to the SHACL template generator. Includes test cases and README documentation.

#### Swagger disable links
[PR #276](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/276) -- August

Added `--disableLinks` flag to the Swagger generator. When enabled, no OpenAPI links are generated -- useful for read-only or standalone API specs.

#### Compact mode
[PR #277](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/277) -- August

Added JSON-LD compact mode for primitive values in the Swagger generator. Primitives can now be serialized in compact JSON-LD format, reducing verbosity.

#### Expanded JSON-LD mode
Direct commits -- August

Added CLI parameters for expanded JSON-LD mode and compacted JSON-LD primitive values. The Swagger generator can now handle expanded mode with proper test coverage.

#### ProblemDetail support
[PR #278](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/278) -- August

Renamed and added placeholder support for `ProblemDetail` in the Swagger generator. REST error responses following RFC 7807 are now properly represented in generated Swagger specs.

#### Skip abstract classes
[PR #279](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/279) -- August

Abstract classes are now skipped in endpoint generation. Prevents non-instantiable classes from appearing as API endpoints.

#### Label whitelist
[PR #280](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/280) -- August

Added `--labelWhitelist` flag to support a whitelist for labels in the SHACL generator. Allows fine-grained control over which labels are included in generated shapes.

#### Knowledge Graph improvements
[PR #281](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/281) -- August

Added `rdfs:seeAlso` on class level and `vann` as prefix for Knowledge Graph visualization purposes. Quick wins for improving SHACL output in KG contexts.

#### Primary language flag
Direct commit -- August

Added a `--primaryLanguage` flag to indicate which language to use when generating certain assets from multilingual models. Allows fine-grained control per specification.

#### Codelist SHACL fix
[PR #282](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/282) -- September

Removed the mandatory class requirement for codelists in SHACL generation. Codelists no longer need a mandatory class to generate valid SHACL.

#### Embedded Swagger variant
[PR #287](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/287) -- September

Added an embedded variant of the Swagger generator. This variant can be used as a library component rather than a standalone CLI tool. Controlled with `--generateEmbedded` flag.

#### CI pipeline package
[PR #292](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/292) -- November

Added the `oslo-pipeline-ci` package containing all CI scripting and test suite. Includes Docker support, improved logging, and Makefile updates.

#### Translation on spec level
Direct commits -- October

Added translation and language flags on specification level instead of only globally. Allows `autotranslate` to work when changing `primaryLanguage` at the spec level.

#### int32-int64 datatype
Direct commit -- October

Fixed the `int32`/`int64` datatype handling in the Swagger generator. These numeric types were not being correctly represented in generated OpenAPI specs.

#### PascalCase components
Direct commit -- October

The Swagger generator now uses PascalCase for OpenAPI component names as expected by the OSLO editorial guidelines. Previously names could deviate from the expected casing.

#### Multilingual improvements
Direct commit -- October

Changes for better supporting the multilingual approach. Ensures language handling works correctly when generating assets for multiple languages from the same model.

#### Circular reference fix
[PR #298](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/298) -- October

Added more accurate detection of dummy parents to `findAllAttributes` to prevent incorrect circular reference warnings. When the converter creates placeholder parent objects, these are now properly filtered out.

#### Compact mode types
[PR #299](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/299) -- October

Fix for the Swagger generator to generate correct types in compact mode. Literal and LangString must remain objects, even in compact mode, to allow specifying the type using `@type`.

#### SKOS concept expansion
[PR #300](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/300) -- October

Added a hidden `--addConceptAttributes` flag to add SKOS Concept attributes to enumerations. Enums with attributes now generate class-like schemas.

#### Side diagrams
[PR #306](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/306) -- November

The EA extractor and converter now support side diagrams. These allow embedding `ProblemDetail` and other REST artefacts alongside the main model. The converter and extractor both include new logic to process these additional diagrams.

#### Literals without type
[PR #308](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/308) -- November

Literals can now be generated without `@type` when not required. Previously all literals required an explicit type annotation. Includes updated tests for optional `@type` on literals.

#### Nested concept schemes
[PR #311](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/311) -- November

Added support for nested `skos:ConceptScheme` structures. Concepts within nested schemes are now correctly resolved in SHACL and other generators.

#### SKOS Concept shape fix
[PR #312](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/312) -- November

Shapes with URI `skos:Concept` are now kept in SHACL if they have attributes. Previously these shapes were filtered out even when they contained meaningful property definitions.

#### xone subclass support
Direct commits -- December

Added logic to deal with subclasses of `xone` in the Swagger generator. Test cases were added to verify correct handling.

#### Default type pattern
[PR #323](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/323) -- December

Added `default` to the `@type` pattern in the Swagger generator. Ensures generated schemas have a sensible default type annotation.

#### Markdown generator
Direct commits -- March-April

New Markdown generator (`@oslo-flanders/markdown-generator`) introduced for generating Markdown documentation from UML models. Includes markdown builder, baseURI parameter support, and test cases.

#### Swagger scoped context
Direct commit -- March

The Swagger generator now uses scoped JSON-LD context files. Instead of loading the full context, it follows the scoped context specific to each class, improving accuracy of generated schemas.

#### Overview image count
Direct commits -- December

Added `overviewImageCount` metadata flag to the `oslo-pipeline-ci`. Allows tracking how many overview images are generated per publication point.

---

### Core and data model

#### Store equality
[PR #204](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/204) -- January

Added support for the `areStoresEqual` method in `oslo-core`. Allows comparing two quad stores for equality, useful for validation and testing.

#### Connector and cardinality fixes
Direct commits -- February

Fixed cardinality deduction for reverse tags from the original connector. Fixed source/target tags on self-association classes. Fixed general connector cases. Corrected URL for SQLite database.

#### DataTypes exposure and OutputFormat
Direct commits -- February

Exposed DataTypes map from `oslo-core` for use by generators. Added `application/problem+json` to OutputFormat for RFC 7807 ProblemDetail error responses in Swagger specs.

#### Prefix caching and attribute expansion
Direct commits -- February

Cached prefix.cc lookup in `oslo-core` constants for performance. Expanded `findAllAttributes` to also search referenced classes, ensuring inherited attributes from referenced types are found.

#### Centralised yargs instance
[PR #210](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/210) -- February

Created a centralised `createYargsInstance` function reused across all CLI tools to prevent duplicate parameter definitions and ensure consistent argument parsing behaviour.

#### Code cleanup and type renaming
Direct commits -- March

Cleaned up the Swagger generator code and fixed a circular dependency in `findAllAttributes`. Renamed types from `OpenAPI` to `Swagger` for consistency across the codebase.

#### Abstract and root class groundwork
Direct commits -- March

Added `AbstractClass` and `RootClass` types to the EA converter. Updated the EA extractor to retrieve abstract and root flags from UML models. Added `isAbstractClass` and `isRootClass` methods to QuadStore in `oslo-core`.

#### Default namespaces for dcatapvl
Direct commit -- March

Added default namespaces useful for the DCAT-AP-VL application profile, ensuring these are available without manual configuration.

#### Filter duplicate attributes
Direct commit -- March

Added filtering of duplicate attributes inherited from parent classes in `oslo-core`. Prevents the same attribute from appearing multiple times in generated output when inherited through multiple paths.

#### Code cleanup
[PRs #211](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/211), [#215](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/215) -- March

Code cleanup across the repository for improved readability. Includes removal of unused code and mappings directory.

#### Context inheritance
[PR #219](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/219) -- April

Added `--allowDoubleTyping` parameter to the JSON-LD context generator. When enabled, inherited attributes are pushed down so each type has a complete object in the context file.

#### Abstract and root classes
[PR #228](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/228) -- April

Added `isAbstractClass` and `isRootClass` flags to `oslo-core`. Abstract classes may not be initialized in implementations. Root classes indicate which class is the root of an API.

#### Abstract and root class propagation
[PR #232](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/232) -- April

Fixed root and abstract class propagation in the EA converter. The flags were not being propagated to the intermediary format correctly.

#### Toolchain fixes
[PR #233](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/233) -- April

Multiple fixes split off from larger pull requests:
- Fixed typos in logging
- Exposed DataTypes for Swagger
- Extended OutputFormat for Swagger error responses (`application/problem+json`)
- Fixed circular dependency in `findAllAttributes`
- Made `ensureOutputDirectory` recursive
- Passed logger to `findAllAttributes` in context, SPARQL, and Swagger generators
- Renamed CLI arg for context inheritance

#### Missing description warning
[PR #237](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/237) -- May

The toolchain no longer warns about missing descriptions when the element is a primitive datatype. Primitives typically don't have descriptions, making the warning noise.

#### BOM flag support
Direct commit -- May

Added support for the BOM (Byte Order Mark) flag from UTF-8 encoded files. Ensures files with BOM are correctly parsed by the toolchain.

#### Dependency upgrades
[PR #244](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/244) -- June

Major refresh of dependencies across the entire toolchain:
- Bumped Node.js requirement to `>=22`
- Upgraded `better-sqlite3` to `12.x` for Node 24 compatibility
- Upgraded `n3` to `2.x`
- Upgraded `jsonld` to `9.x`
- Upgraded `rdf-parse` to `5.x`
- Upgraded `rdf-serialize` to `5.x`
- Upgraded `yargs` to `18.x`
- Upgraded `esbuild` to `0.28`
- Upgraded `marked` to `18.0.0`
- Upgraded `@types/node` to `25.x`
- Upgraded `csv-parse` to `6.2.1`
- Upgraded `inversify` to `7.x` (higher not possible due to ESM)
- Upgraded `reflect-metadata` to `0.2.x`
- Upgraded `alasql` to `4.17.x`
- Added README documenting which libraries cannot be upgraded further

#### Typed constants
Direct commit -- June

All string literals across the toolchain were extracted into typed constants. Improves maintainability and reduces the risk of typos in string comparisons.

#### baseURI parameter
Direct commits -- April

Introduced a `baseURI` parameter across generators. Allows specifying the base URI for generated artefacts, making the output environment-aware. Includes refactoring of splitURI to core.

#### Overview image
Direct commit -- April

Added an overview image to the documentation. Shows the toolchain architecture at a glance.

#### gDay datatype
Direct commit -- September

Added `https://www.w3.org/2001/XMLSchema#gDay` as a primitive datatype. Supports modelling of recurring day-of-month concepts.

#### TypeScript error boundary
Direct commit -- November

Added an error boundary for TypeScript build issues. Prevents the build from failing with unhelpful error messages when certain TypeScript configurations are incompatible.

---

### Validation

#### Conventional commits
[PR #245](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/245) -- June

Added `husky` for enforcing [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). Ensures all commits follow the conventional commit format for automated changelog generation and semantic versioning.

#### Improved error messages
[PR #248](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/248) -- June

Improved error messages in the JSON-LD validator. Now specifies the specification type since different rules apply for the same error depending on whether it's a vocabulary or application profile.

#### Filter assigned URIs
[PR #250](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/250) -- June

The JSON-LD validator now filters `assignedURIs` by vocabulary. Only missing classes or attributes that are part of the current vocabulary are reported, reducing false positives.

#### Validator fixes
[PR #251](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/251) -- June

Combined fixes for the JSON-LD validator including the URI filtering improvement.

#### Abbreviation checker
[PR #262](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/262) -- July

Added an abbreviation checker to the JSON-LD validator. Detects when string values contain abbreviations or comma-separated lists (like "bv." or "bijv.") and reports them as editorial issues.

#### Language option fix
[PR #263](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/263) -- July

Fixed the `--language` option in the JSON-LD validator. The option was not being properly recognized, causing issues with multilingual models.

#### URN logging
Direct commit -- July

Added URN to logging in the JSON-LD validator. When reporting validation errors, the URN of the problematic element is now included for easier debugging. Also fixed language value handling when `--language` is not set.

---

### Whitelist

#### ThermAI URIs
[PR #227](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/227) -- April

Added new URIs to the whitelist based on the ThermAI project.

#### geonames
Direct commit -- April

Added the [geonames](https://www.geonames.org/ontology#) ontology URI to the whitelist for geographical location concepts.

#### URI fixes
[PR #229](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/229) -- April

Fixed URIs for Belgif and `data.vlaanderen.be`. Belgif uses HTTP while `data.vlaanderen.be` uses HTTPS.

#### ESCO URI
Direct commit -- May

Added the ESCO (European Skills, Competences, Qualifications and Occupations) model URI to the whitelist.

#### geodcat-ap-vl
Direct commit -- June

Added new namespaces from the GeoDCAT-AP-VL application profile to the whitelist.

#### saref4watr
Direct commit -- July

Added the SAREF4WATR (Smart Applications for Water) ontology to the whitelist.

#### DPV
Direct commit -- July

Added the [Data Privacy Vocabulary (DPV)](https://w3id.org/dpv#) to the whitelist for privacy-related data models.

#### Mobility namespace
Direct commit -- September

Added `purl.eu/ns/mobility/` as a whitelisted namespace for mobility-related ontologies.

#### AWV ontologies
[PR #309](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/309) -- November

Added required ontologies for the Agency for Roads and Traffic (AWV).

#### FIBO Contracts
Direct commit -- November

Added the [FIBO Contracts](https://spec.edmcouncil.org/fibo/ontology/FND/Agreements/Contracts/) ontology URI to the whitelist for financial and contractual data models.

#### CloudEvents
Direct commit -- November

Added the CloudEvents URI to the whitelist for event-driven architecture models.

#### XHTML vocabulary
Direct commit -- December

Added the XHTML vocabulary to the whitelist.

#### Linked Art and EDTF
Direct commit -- December

Added the [Linked Art](https://linked.art/) and [EDTF](https://www.loc.gov/standards/datetime/) (Extended Date/Time Format) URIs to the whitelist for cultural heritage and temporal data models.

---

### Tests

#### Association test case
[PR #190](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/190) -- January

Added a K28 test case to the test suite for associations in the `Best-Add v3 XMIexport.xml` model.

#### findAllAttributes tests
Direct commits -- October

Added unit tests for the `findAllAttributes` method in `oslo-core`. Tests cover the corrected circular reference detection and dummy parent filtering.

#### Static asset checker
[PR #310](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/310) -- November

Added a checker that detects whether static assets from the thema repository would override generated artefacts. Helps avoid silent regressions where manually maintained files accidentally replace generated output.

---

## Additional changes (no dedicated PR or commit)

Beyond the items listed above, the following changes were made throughout 2026.

### Whitelist additions (direct commits, already listed above)

| Namespace | Added |
|---|---|
| `geonames` ontology | April |
| `ESCO` model URI | May |
| `geodcat-ap-vl` namespaces | June |
| `DPV` (Data Privacy Vocabulary) | July |
| `saref4watr` | July |
| `purl.eu/ns/mobility/` | September |
| `FIBO Contracts` | November |
| `CloudEvents` | November |
| `XHTML` vocabulary | December |
| `Linked Art & EDTF` | December |

### Documentation and tooling

- Added [generate.sh](/generate.sh) script for local toolchain runs
- Added [Datastandard release process](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/wiki/Datastandard-release-process) wiki page (June)
- Added [Tweaking the publication point](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/wiki/Tweaking-the-publication-point) wiki page (March)
- Updated [Technical Guidelines](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/wiki/Technical-Guidelines) wiki page (April)
- Updated [Editorial Guidelines](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/wiki/Editorial-Guidelines) wiki page (July)
- Added Mermaid diagram to documentation (April)
- Added overview image to documentation (April)
- Conventional commits setup with Husky (June)
- Code cleanup across multiple packages (March, April, August)

---

## Tutorials -- *Learning-oriented, step-by-step*

*New capabilities you can try out for the first time, with guided walkthroughs.*

### Running the toolchain locally with `generate.sh`

A new [generate.sh](/generate.sh) script was introduced (March 2026) to automatically run a small local transformation cycle. You can now pass a local directory to it:

```bash
./generate.sh --input /path/to/your/.eap
```

See the [Getting Started](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/wiki/Getting-Started) page for basic usage.

### generate.sh improvements

In April 2026 the script was extended with:
- JSON-LD validator integration (`--run-validator`)
- Support for accepting a local directory as input
- Better error handling

### Validating your Swagger output locally

The Swagger generator now supports an embedded validator using the `openapi-generator-maven-plugin`. This validates your generated OpenAPI specs as part of the pipeline without needing a separate tool. Enable it with the new `generateEmbedded` flag.

### Bundling a datastandard release

A new datastandard release process was documented on the [Datastandard release process](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/wiki/Datastandard-release-process) wiki page. It explains how to:

1. Document changes in `CHANGELOG.md` (following [Keep A Changelog](https://keepachangelog.com/en/1.0.0/))
2. Create a Git tag in your thema repository
3. Create a publication on the publication environment
4. Enable the bundler to freeze external resources (vocabularies, ontologies, Swagger docs) as stable assets

### Creating Mermaid diagrams

Added Mermaid diagram generation to the toolchain (April 2026). Include `.njk` (Jinja) templates in your publication point to render architecture diagrams alongside your HTML output.

---

## Reference -- *Information-oriented, precise descriptions*

*Complete, authoritative descriptions of new packages, parameters, flags, and types.*

### New packages in 2026

| Package | Version | Description | Added |
|---|---|---|---|
| `@oslo-flanders/sparql-generator` | `1.1.0` | Generates SPARQL queries from UML models | January |
| `@oslo-flanders/rml-template-generator` | (in-development) | Generates RML (RDF Mapping Language) templates | January-February |
| `@oslo-flanders/markdown-generator` | (in-development) | Generates Markdown documentation from models | March-April |
| `@oslo-flanders/codelist-generator` | `1.1.0` | Generates codelist artefacts | (new tag) |
| `@oslo-flanders/examples-generator` | `1.1.0` | Generates example instances | (new tag) |
| `@oslo-flanders/stakeholders-validator` | `1.1.0` | Validates stakeholder information | (new tag) |
| `@oslo-flanders/jsonld-validator` | `1.1.0` | Validates JSON-LD output | (new tag) |

### New generator flags and parameters

| Flag/Parameter | Generator | Description | Added |
|---|---|---|---|
| `--allowDoubleTyping` | `contextgenerator` | Enable context inheritance | March |
| `--excludeClasses` | `swaggergenerator`, `shaclgenerator` | Exclude specific classes | June-August |
| `--excludeProperties` | `swaggergenerator`, `shaclgenerator` | Exclude specific properties | June-August |
| `--disableLinks` | `swaggergenerator` | Omit OpenAPI links | August |
| `--format yaml` | `swaggergenerator` | Output YAML instead of JSON | August |
| `--separateProperties` | `swaggergenerator` | Separate property components | August |
| `--compactMode` | `swaggergenerator` | Compact JSON-LD primitives | August |
| `--expandedMode` | `swaggergenerator` | Expanded JSON-LD mode | August |
| `--primaryLanguage` | (global) | Language for generated assets | August |
| `--labelWhitelist` | `shaclgenerator` | Whitelist for labels | August |
| `--generateEmbedded` | `swaggergenerator` | Embed OpenAPI validator | September |
| `--addConceptAttributes` | `swaggergenerator` | Add SKOS Concept attributes to enums | October |
| `--checkAbbreviations` | `jsonld-validator` | Check for abbreviations | July |
| `--overviewImageCount` | `pipeline-ci` | Metadata flag for overview images | December |

### New primitive data types

| Type | Added |
|---|---|
| `xsd:language` (BCP47/ISO639) | July |
| `xsd:gDay` | September |
| `int32` / `int64` datatype fix | October |

### New core concepts

| Concept | Description | Added |
|---|---|---|
| Abstract class support | Classes can now be marked as `abstract` and are excluded from endpoint generation | March-April |
| Root class support | Classes can be marked as `root` to indicate API entry points | March-April |
| SHACL inheritance | SHACL shapes now respect class inheritance hierarchies | January |
| Enumeration as Shape | Enumerations are treated as `Shape` instead of `Property` in SHACL | June |
| `rdfs:seeAlso` on classes | Added for Knowledge Graph visualization purposes | August |
| Side diagrams | Support for embedding ProblemDetail and other REST artefacts | November-December |
| Nested concept schemes | `skos:ConceptScheme` hierarchies are now resolved correctly | November-December |
| xone subclass support | Subclasses of `xone` are now handled correctly in Swagger | December |
| `@type` default pattern | Added default `@type` pattern for Swagger schemas | December |

### CI/CD pipeline additions

| Feature | Description | Added |
|---|---|---|
| `oslo-pipeline-ci` | Full CI scripting and test suite as a package | October |
| Conventional commits enforcement | Husky + commitlint for conventional commits | June |
| Bundle release job | Dedicated CI job for datastandard bundling | June |
| Overview image count metadata | `overviewImageCount` flag for pipeline | December |

### Dependency upgrades (major)

| Dependency | Version | Reason |
|---|---|---|
| Node.js | `>=22` | Required for newer package compatibility |
| `better-sqlite3` | `12.x` | Node 24 compatibility |
| `n3` | `2.x` | Major version bump |
| `jsonld` | `9.x` | Major version bump |
| `rdf-parse` | `5.x` | Major version bump |
| `rdf-serialize` | `5.x` | Major version bump |
| `yargs` | `18.x` | CLI argument parsing |
| `esbuild` | `0.28` | Build tooling |
| `marked` | `18.0.0` | Markdown parsing |
| `@types/node` | `25.x` | TypeScript definitions |
| `csv-parse` | `6.2.1` / `7.0.3` | CSV parsing |
| `inversify` | `7.x` | DI framework (stuck at 7.x due to ESM) |

---

## Explanation -- *Understanding-oriented, conceptual background*

*Why these changes matter and how they fit together.*

### The big picture: Swagger becomes a first-class citizen

The single largest theme of 2026 was making the Swagger generator production-ready. At the start of the year, the Swagger generator was functional but monolithic. By year's end it had been:

- Refactored into separate components (schemas, links, properties)
- Made configurable with 10+ new CLI flags
- Extended with YAML support, compact/expanded JSON-LD modes, ProblemDetail support, and embedded validation
- Published as a standalone `@oslo-flanders/swagger-generator@1.1.0` package

This reflects a shift in OSLO: REST API specifications are now a primary output artefact, alongside HTML, SHACL, and RDF.

### The data model matures: abstract classes, root classes, and inheritance

Three interconnected changes -- abstract classes, root classes, and JSON-LD context inheritance -- together make the OSLO data model more expressive for API-first design:

- Abstract classes signal "do not instantiate this" -- essential for vocabularies where some classes exist only as conceptual parents.
- Root classes identify API entry points, bridging the gap between UML modelling and REST endpoint design.
- Context inheritance pushes down inherited attributes so each type has a complete picture -- critical for JSON-LD processors that don't traverse `rdfs:subClassOf`.

### The bundler: making releases reproducible

The new datastandard release process and bundler address a fundamental challenge: how do you freeze a snapshot of a datastandard so it remains referenceable years later?

The bundler:
1. Collects generated artefacts (SHACL, RDF, Swagger, context)
2. Fetches and freezes external ontologies (DCTerms, W3C, schema.org, etc.)
3. Writes everything into a stable `/resources` directory per publication
4. Fails the build if any external resource can't be fetched

This makes OSLO datastandards self-contained and independently verifiable -- critical for legal and governance requirements.

### Validation culture: catching errors earlier

Several 2026 additions share a common theme: shift validation left:

| Addition | What it catches |
|---|---|
| Abbreviation checker | Editorial quality issues in definitions |
| Embedded Swagger validator | OpenAPI spec compliance |
| Static asset overrule checker | Silent regressions from conflicting files |
| JSON-LD validator fixes | Missing definitions, incorrect URIs, language issues |
| Husky + commitlint | Enforces conventional commit format |

Together, these reduce the feedback loop from "deploy and wait for CI" to "commit and see immediately."

### Side diagrams and ProblemDetail: REST-first modelling

The side diagrams feature ([#306](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/306)) and ProblemDetail support reflect a growing use case: modelling REST APIs directly in UML. Instead of maintaining API documentation separately from your domain model, you can now:

- Define REST-specific artefacts (ProblemDetail, error responses) as side diagrams in EA
- Have the toolchain embed them automatically into Swagger output
- Keep domain logic and API logic in a single model

### The tooling stack gets an upgrade

The June dependency refresh ([#244](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/244)) was not cosmetic. By bumping Node.js to `>=22`, the toolchain:

- Gains access to modern JavaScript features
- Keeps pace with the NPM ecosystem (many older packages were no longer receiving security patches)
- Enables future ESM migration (blocked for now on `inversify`)

The `husky` + `commitlint` addition ([#245](https://github.com/Informatievlaanderen/OSLO-UML-Transformer/pull/245)) also professionalizes the development workflow, ensuring all commits follow [Conventional Commits](https://www.conventionalcommits.org/) -- which in turn enables automated changelog generation and semantic versioning.

---

## Timeline -- Key milestones in 2026

```mermaid
gantt
    title OSLO UML Transformer -- 2026 Timeline
    dateFormat  YYYY-MM
    axisFormat  %b

    section Generators
    SHACL Inheritance support       :done, 2026-01, 1M
    RML Template generator          :done, 2026-01, 2M
    SPARQL Generator                :done, 2026-01, 1M
    Markdown Generator              :done, 2026-03, 2M
    Swagger refactor & configurability :done, 2026-02, 4M
    Swagger YAML support            :done, 2026-08, 1M
    Swagger embedded validator      :done, 2026-09, 1M
    Side diagrams & ProblemDetail   :done, 2026-11, 2M

    section Core
    Abstract & Root classes         :done, 2026-03, 2M
    JSON-LD context inheritance     :done, 2026-03, 1M
    Dependency upgrade (Node 22+)   :done, 2026-06, 1M
    XSD language type               :done, 2026-07, 1M
    Nested concept schemes          :done, 2026-11, 1M
    xone subclass support           :done, 2026-12, 1M

    section CI & DevOps
    Husky + conventional commits    :done, 2026-06, 1M
    Datastandard bundler            :done, 2026-06, 1M
    oslo-pipeline-ci package        :done, 2026-10, 2M
    Static asset checker            :done, 2026-11, 1M

    section Quality
    Abbreviation checker            :done, 2026-07, 1M
    JSON-LD validator fixes         :done, 2026-06, 1M
    SHACL exclude flags             :done, 2026-08, 1M
```

---

## Stats at a glance

| Metric | 2026 |
|---|---|
| Commits | ~850 |
| Pull requests merged | 56 |
| Meaningful direct commits tracked | 34+ |
| New packages | 4+ |
| New CLI flags | 15+ |
| Dependency upgrades | 20+ |
| Whitelist additions | 10+ |
| Wiki pages updated/added | 4 |

---

*Generated from the commit history, pull requests, and wiki changelog of the [OSLO-UML-Transformer](https://github.com/Informatievlaanderen/OSLO-UML-Transformer) repository.*
