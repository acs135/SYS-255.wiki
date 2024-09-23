# Commands
- `chown` changes the owner of a file or directory
- `chgrp` changes the group of a file or directory
- `chmod` changes the permissions of a file or directory
- `useradd` will create a new user
- `groupadd` will create a new group
- `usermod` will modify a user to add or remove groups
# Permission Categories
Each file or directory has three categories of permissions:
- User (u): The owner of the file or directory
- Group (g): A group of users who are assigned specific permissions for the file or directory
- Other (o): All other users who have access to the system but are neither the owner nor in the file's group
# Types of Permissions
There are three types of permissions that can be granted:
- Read (r): Allows the user to view the contents of a file. For a directory, it allows the user to list the contents.
- Write (w): Allows the user to modify the contents of a file (edit, delete). For directories, it allows the user to create, delete, or rename files within the directory.
- Execute (x): Allows the user to execute a file (run a script or binary). For a directory, it allows the user to access and enter the directory (change into the directory with the `cd` command).
# Permission Notation
## Symbolic Notation:
Permissions are represented by characters. For example, when you run the `ls -l` command, you will see something like this:
`-rw-r--r--`
- The first character (`-`) indicates the type of file (`-` for regular files, `d` for directories).
- The next three characters (`rw-`) represent the owner's permissions: read (r), write (w), but no execute (x).
- The next three characters (`r--`) represent the group's permissions: read (r) only.
- The next three characters (`r--`) represent others' permissions: read (r) only.
## Numeric Notation (octal):
Permissions can be represented using a three-digit octal number, each permission type has a value:
- Read (r) = 4
- Write (w) = 2
- Execute (x) = 1  
To calculate permissions, you add these values together for each category (user, group, others). For example, `rw-r--r--` becomes:
- Owner (`rw-`): 4 (read) + 2 (write) = 6
- Group (`r--`): 4 (read) = 4
- Others (`r--`): 4 (read) = 4
So `rw-r--r--` in numeric form is `644`.
# Changing Permissions
You can modify file and directory permissions using the `chmod` (change mode) command. It can be used with either symbolic or numeric notation.
## Using Symbolic Notation:
You can grant or remove permissions using the letters `u`, `g`, `o` for user, group, others, and `+`, `-`, `=` to add, remove, or set permissions, respectively.

For example:
- To grant the execute permission to the user (owner) of a file:
	`chmod u+x file.txt`
- To remove the write permission from the group:
	`chmod g-w file.txt`
- To set the permissions of others to read-only:
	`chmod o=r file.txt`
## Using Numeric Notation:
You can set permissions by specifying the three-digit octal number.

For example:
- To give the owner read, write, execute permissions, the group read-only, and others no permissions:
	`chmod 740 file.txt`
# Ownership of Files
Every file and directory has an owner and a group associated with it. The owner and group can be changed using the `chown` (change ownership) command.

For example:
- To change the owner of a file:
	`sudo chown newowner file.txt`
- To change the group of a file:
	`sudo chown :newgroup file.txt`
- To change both the owner and the group:
	`sudo chown newowner:newgroup file.txt`
# Default Permissions (umask):
The `umask` command sets the default permissions for new files and directories when they are created. By default, new files are created with `666` (read and write for everyone) and new directories are created with `777` (read, write, and execute for everyone). The umask subtracts permissions from these defaults.

For example:
- A `umask` of `022` will subtracts `2` (write) from the group and others, resulting in files being created with `644` (rw-r--r--) and directories with `755` (rwxr-xr-x).
You can check the current umask value by typing:
	`umask`
# Special Permissions (SUID, SGID, sticky bit)
In addition to the standard permissions, Linux also has special permissions:
- SUID (`u+s`): A file with SUID always executes as the user who owns the file, regardless of the user passing the command. If the file owner doesn't have execute permissions, then use and uppercase S here.
- SGID (`g+s`): If set on a file, it allows the file to be executed as the group that owns the file (similar to SUID). If set on a directory, any files created in the directory will have their group ownership set to that of the directory owner.
- Sticky Bit (`o+t`): This permission does not affect individual files, however, at the directory level, it restricts file deletion. Only the owner (and root) of a file can remove the file within that directory.
To set special permissions using the numerical method, a fourth, preceding digit needs to be passed. The digit is calculated similarly to the standard permission digits:
- SUID = 4
- SGID = 2
- Sticky = 1
For example:
	`chmod 2770 directory/` will set SGID on directory (`drwxrws---`).