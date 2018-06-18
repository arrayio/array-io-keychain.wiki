# Keychain Linux/Unix recommended security settings

First we install the keychain app with the following permissions:

```shell
chown keychain /usr/bin/keychain
chmod 4755 /usr/bin/keychain
```

Now we have a suid bit on, and upon execution of keychain app it will run with the following credentials:

* euid=keychain
* uid=user
* saveduid=keychain


The keychain is running fork() inside itself, and changes credentials in the  child process by calling setresuid():

* euid=user
* uid=user
* saveduid=user

The child process is then replaced by GUI app:

exec("./GUI");

And now GUI runs with the same credentials:

* euid=user
* uid=user
* saveduid=user

## Motivation

Privilege separation isolates encryption keys from the user and GUI process. It will reduce the attack surface in case a user is compromised or there is an exploitable bug that allows gaining user privileges.