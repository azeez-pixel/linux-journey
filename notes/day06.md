# Day 6: Permissions
Learned: read, write and execute permissions for owner, group and others; r=4, w=2, x=1.
Commands: chmod 600 file = owner read/write only; chmod u+x file = add execute for owner.
Commands: chmod u-x file = remove execute; chown root file = change owner; chgrp group file = change group.
Commands: umask = show the mask removed from new files (0022 gives files 644, folders 755).
Practised: chmod (numbers and letters), reading ls -l, umask, chown for the owner.
Studied: chgrp and the group part of chown owner:group.
Mistake: typed chmod u-1 instead of u-x. Fixed it: letters are for symbolic mode, digits are for numeric mode.
Review: umask maths, digit by digit (666 minus the mask for files, 777 for folders).
