Run keychain. Its credentials:
* euid=keychain
* uid=user
* saveduid=keychain

Then run fork(), and by calling setresuid() change credentials in the  child process:  
* euid=user
* uid=user
* saveduid=user

Then run GUI:
exec("./GUI");

GUI credentials:
* euid=user
* uid=user
* saveduid=user

