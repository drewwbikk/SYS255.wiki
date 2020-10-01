An understanding of basic linux user, group and file permissions is necessary to build, deploy and secure linux systems.

# Creating Groups

When a user is created, a group with their username is also created. To create another group, use the command `addgrp <groupname>`.

# Adding Group Members

To add a user to a group, use the command `usermod -aG <group> <user>`. The -aG flag signifies add to Group.

# Linux File Permissions

Each file or directory will have a string of 10 characters setting permissions.

The first character identifies the type of entry that is being listed. If it is a dash `-` it is a file. If it is the letter `d` it is a directory.

The next nine characters represent the settings for the three sets of permissions.

The first three characters show the permissions for the user who owns the file (user permissions).

The middle three characters show the permissions for members of the file’s group (group permissions).

The last three characters show the permissions for anyone not in the first two categories (other permissions).

There are three characters in each set of permissions. The characters are indicators for the presence or absence of one of the permissions. They are either a dash `-` or a letter. If the character is a dash, it means that permission is not granted. If the character is an `r`, `w`, or an `x`, that permission has been granted.

The letters represent:

`r`: Read permissions. The file can be opened, and its content viewed.

`w`: Write permissions. The file can be edited, modified, and deleted.

`x`: Execute permissions. If the file is a script or a program, it can be run (executed).

For example:

`---` means no permissions have been granted at all.

`rwx` means full permissions have been granted. The read, write, and execute indicators are all present.

# Adjusting rwx for user, group, and other

The command to change file permissions is `chmod`.

### To use `chmod` to set permissions, we need to tell it:

Who: Who we are setting permissions for.

What: What change are we making? Are we adding or removing the permission?

Which: Which of the permissions are we setting?

We use indicators to represent these values, and form short "permissions statements" such as `u+x`, where `u` means "user" (who), `+` means add (what), and `x` means the execute permission (which).


### The "who" values we can use are:

`u`: User, meaning the owner of the file.

`g`: Group, meaning members of the group the file belongs to.

`o`: Others, meaning people not governed by the u and g permissions.

`a`: All, meaning all of the above.

If none of these are used, chmod behaves as if “a” had been used.


### The "what" values we can use are:

`–`: Minus sign. Removes the permission.

`+`: Plus sign. Grants the permission. The permission is added to the existing permissions. If you want to have this permission and only this permission set, use the = option, described below.

`=`: Equals sign. Set a permission and remove others.

### The "which" values we can use are:

`r`: The read permission.

`w`: The write permission.

`x`: The execute permission.