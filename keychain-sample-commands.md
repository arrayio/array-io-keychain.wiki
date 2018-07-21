### Create command
```json
// "encrypted" is a duplicate: since cipher is stated below, it presumes encryption with cipher
{
  "command": "create",
  "params":
   {
      "keyname": "test1",
      "encrypted": true, 
      "cipher": "aes256",
      "curve": "secp256k1"
  }
}
```

### Sign command

```json
{
  "command": "sign",
  "params":
  {
    "chainid": "de5f4d8974715e20f47c8bb609547c9e66b0b9e31d521199b3d8d6af6da74cb1",
    "transaction": "871689d060721b5cec5a010080841e00000000000011130065cd1d0000000000000000",
    "kind": "bitshares",
    "keyname": "test1",
  }
}
```

### List command
```json
{
  "command": "list"
}
```

### Remove command

```json
// lets not implement for now
{ 
  "command": "remove",
  "params": 
  {
    "keyname": "test1"
  }
}
```

### Public_key command

```json
{ 
  "command": "public_key",
  "kind": "bitshares", // optional
  "params": 
  {
    "keyname": "test1"
  }
}
```