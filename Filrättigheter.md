## Filrättigheter i linux.

Ex.
`drwxrwxrwx` = "Dr" "User" "Group" "All"

Den är uppdelad i fyra delar, "d" "rwx" rwx" rwx"

d = Direcory  
r = Read  
w = Write  
x = Executable  

chmod "User""Group"All" Filnamn  
T.ex. `chmod 777 test.txt`

7 = rwx  
6 = rw-  
5 = r-x  
4 = r--  
3 = -wx  
2 = -w-  
1 = --x  

chown "User":"Group" filnamn  
T.ex. `chown root:root test.txt`