Create command

{
  "command": "CMD_CREATE",
  "params":
   {
      "keyname": "test1",
      "encrypted": true,
      "algo": "CIPHER_AES256",
      "curve": "CURVE_SECP256K1"
  }
}
***

Sign command

{
  "command": "CMD_SIGN",
  "params":
  {
    "chainid": "de5f4d8974715e20f47c8bb609547c9e66b0b9e31d521199b3d8d6af6da74cb1",
    "transaction": "871689d060721b5cec5a010080841e00000000000011130065cd1d0000000000000000",
    "keyname": "test1"
  }
}
***

List command

{
  "command": "CMD_LIST"
}
***

Remove command

{ 
  "command": "CMD_REMOVE",
  "params": 
  {
    "keyname": "test1"
  }
}
***

Public_key command

{ 
  "command": "CMD_PUBLIC_KEY",
  "params": 
  {
    "keyname": "test1"
  }
}