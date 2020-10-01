An understanding of basic linux user, group and file permissions is necessary to build, deploy and secure linux systems.

## Creating Groups

When a user is created, a group with their username is also created. To create another group, use the command `addgrp <groupname>`.

## Adding Group Members

To add a user to a group, use the command `usermod -aG <group> <user>`. The -aG flag signifies add to Group.

## Adjusting rwx for user, group, and other

The command for adjusting read, write, and execute permissions is `chmod`. The first argument of that command is going to be formatted like this: `<u, g, o>-<rwx>`. 