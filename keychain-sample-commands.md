Create command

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

### Sign command

```json
{
  "command": "sign",
  "params":
  {
    "chainid": "de5f4d8974715e20f47c8bb609547c9e66b0b9e31d521199b3d8d6af6da74cb1",
    "transaction": "871689d060721b5cec5a010080841e00000000000011130065cd1d0000000000000000",
    "keyname": "test1",
    "kind": "bitshares"
  }
}
```

List command

{
  "command": "list"
}
***

Remove command

{ 
  "command": "remove",
  "params": 
  {
    "keyname": "test1"
  }
}
***

Public_key command

{ 
  "command": "public_key",
  "params": 
  {
    "keyname": "test1"
  }
}