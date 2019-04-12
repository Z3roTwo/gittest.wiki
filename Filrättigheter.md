## Filrättigheter i linux.

Ex.
d rwx rwx rwx = "Dr" "User" "Group" "All"

d = Direcory  
r = Read  
w = Write  
x = Executable  

rwx = 7

chmod "User""Group"All" Filnamn
T.ex. `chmod 777 test.txt`

chown "User":"Group" filnamn
T.ex. `chown root:root text.txt`