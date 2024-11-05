## Common Errors

### `[AttributeConverterHandler]: Unable to get the URI for the range of attribute`

#### Description
The converter creates a URI registry for every element, attribute, … in the model. When creating the quads the URI for the range is queried, but when setting a non-existing range, there is no URI. This will be a common issue in the toolchain 4.0.

#### Fix

Make sure the range is set to an element that is present in the model or add it to the model. If there is already a type defined on an object that should be present in the model, try reselecting that type.

TODO ADD VIDEO HERE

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

