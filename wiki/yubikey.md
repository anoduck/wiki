```text
# __   __     _     _ _
# \ \ / /   _| |__ (_) | _____ _   _
#  \ V / | | | '_ \| | |/ / _ \ | | |
#   | || |_| | |_) | |   <  __/ |_| |
#   |_| \__,_|_.__/|_|_|\_\___|\__, |
#                              |___/
```

Yubikey
=======

The page covers a basic how-to on how to configure your OpenBSD system to use yubikey to authenticate login
for your system.

If you do not already own a yubikey, then it is advised to purchase the open source alternative TOTP key
rather than the brand name yubikey. This is because several developers have publicly complained about
Yubikey's resolve in keeping it's software components up to date, and it is best to have a functioning device
which is compatible, than an expensive device with an incompatible driver.

Setting up Yubikey to login
----------------------------

OpenBSD supports YubiKey out of the box, and requires no additional software to use one as long as it is
programmed before hand. If your Yubikey is not programmed before hand, then you will need to install the
additional packages to program your key.

1. First thing to do is to install the required packages to program the yubikey. `sudo pkg_add
   yubikey-personalization`.
2. Program slot 2. (leaving slot 1, with the factory programming) `ykpersonalize -2 -a`
3. Record the UID and the KEY. 
4. Create the database directory `mkdir /var/db/yubikey`
5. Set the correct ownership `chown root:auth /var/db/yubikey`
6. Set the correct permissions `chmod 770 /var/db/yubikey`
7. Insert the UID into it's own file: `echo "$YUK_UID" > /var/db/yubikey/$USERID.uid`
8. Insert the KEY into it's own file: `echo "$YUK_KEY" > /var/db/yubikey/$USERID.key`
9. Set ownership `chown root:auth /var/db/yubikey/$USERID.*`
10. Set permissions `chmod 640 /var/db/yubikey/$USERID.*`
11. Enable the authentication style in `/etc/login.conf`. (see below)

### Enabling yubikey authentication in `/etc/login.conf`

To enable yubikey authentication in login.conf you must add it to your login class's authentication list. It
is important to keep `passwd` added to this list until you have verified everything is working correctly, and
are certain there is no possibility of you losing your key or you setup a backup key. 

```conf
auth-defaults:\
    :auth=yubikey,passwd:\
    ...
```

Once you have modified your `/etc/login.conf` file, you are required to rebuild the capability database with
`sudo cap_mkdb /etc/login.conf`. Validate that it works correctly prior to logging out with `ssh
"$USER"@localhost`. Make sure that when you run `sudo ls -l /var/db/yubikey/`, a file with the `.ctr`
extension exists in that directory. This is your login counter file, and it keeps track of the number of times
the authentication has been used.

### References

- [Login_Yubikey](https://www.benzedrine.ch/yubikey.html)
