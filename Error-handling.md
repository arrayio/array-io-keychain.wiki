# Error Handling

If you receive an error message, then the request could not be successfully processed.

All errors have the following format: name and description.

Here you  will find some examples of the error messages.

## Error examples

1. The key was not found. You inserted the key that is not listed on KeyChain. You might need to create a key with this name.

**Field name**|**Type**|**Description**|**Value example**
---|---|---|---
error|`string`|simple error message|`Error: keyfile could not found by keyname`

```javascript
{"error":"Error: keyfile could not found by keyname"}
```

2. Syntactic error - unsupported symbols. 

**Field name**|**Type**|**Description**|**Value example**
---|---|---|---
error|`string`|simple error message|`Parse Error`

```javascript
{"error":"Parse Error"}
```

## Trouble shooter

## Log file