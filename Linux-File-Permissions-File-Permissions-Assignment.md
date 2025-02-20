# Various Useful Linux Commands

### Useradd (ExampleUser)
Adds a new user with the given name.

### Passwd (ExampleUser)
Allows for the changing of a user's password.

### groupadd (ExampleGroup)
Adds a group that is named the chosen group name.

### usermod -aG (ExampleGroup) (ExampleUser)
Adds the chosen user to the chosen group. 

### mkdir (/ExampleDirectory)
creates a directory of the chosen name.

### su - (ExampleUser)
Logs into the selected user account.

### ls -ld (/ExampleDirectory/)
Shows the permissions for the directory.

### chgrp (ExampleGroup) (/ExampleDirectory)
Changes the chosen group to the chosen directory.

### echo ("TestExampleText") > (/ExampleDirectory/(file name).txt)
Creates a file of a chosen name to a chosen directory.

### echo ("TestExampleText") >> (/ExampleDirectory/(file name).txt)
Appends to a file of a chosen name to a chosen directory.

### chmod ((ExamplePermision 1) + (ExamplePermission 2)) (/Example Directory)
Modifies User permissions as requested for the chosen directory.

### chmod (o-(ExamplePermissions)) (/Exampledirectory)
This will remove the chosen permissions that "others" can do with the chosen directory.
To change user permissions use a U instead of the o. Alternatively r will change group permissions. 

### id (ExampleUser)
Shows what groups the selected user belongs to.

### chown ((Owner):(Group)) (/ExampleDirectory/(ExampleText.txt))
Changes the owner of a file along with the group that has group permissions.

# How to read the permissions for any directory
When looking for the permissions of a directory, you will find an assortment of letters and dashes. These are the set permissions for the directory. They can be read as follows:

The user permissions - group permissions - everyone else. 
### R - read

### W - write

### X - execute