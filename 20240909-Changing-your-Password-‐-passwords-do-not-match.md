# Notice

Having noted a few people unable to change the password on RetroNAS receiving a _"passwords do not match"_ error when we have tested and confirmed expected operation from RetroNAS we have raised this notice

## Requirements

The change Password **dialog** requires you to enter your password **twice**, once in each input before selecting OK otherwise your passwords will not match and will fail the confirmation check. To access the second input you must press the **down arrow** key after entering your password in the first input not _tab_. This is dictated by the dialog.

![image](https://github.com/user-attachments/assets/27ae83c7-c5bb-45c2-9f8a-873ee2a7be60)

If you entered matching passwords into both inputs your password will pass the confirmation check and successfully be set for all installed services. This must be followed after installing [additional] tools that require password authentication e.g samba

## Procedure
1. Config -> Password
1. Enter your password in the first box, 
1. Press the down arrow
1. Enter the password again in the second box 
1. Select OK

## When to ask for Support
If you have confirmed your password entry is correct and are still hitting an error, raise and issue referencing this Notice

We have identified a bug that may occur depending on terminal size. It has been fixed in testing branch commit [d336866](https://github.com/retronas/retronas/commit/d336866e2389c24e21a339c7ae895bcdd4bcf9a5). For more information see https://github.com/retronas/retronas/issues/422

## References:
* https://github.com/retronas/retronas/issues/407
* https://github.com/retronas/retronas/issues/418
* https://www.reddit.com/r/retroNAS/comments/1exvoan/retronas_config_change_password_error/
