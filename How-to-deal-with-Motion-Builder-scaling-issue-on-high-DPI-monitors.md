1. Press  Windows Button + R, type “regedit”, and then click OK.  
2. Navigate to the following registry subkey:  
`HKEY_LOCAL_MACHINE > SOFTWARE > Microsoft > Windows > CurrentVersion > SideBySide`  
3. Right-click, select NEW > DWORD (32 bit) Value  
4. Type `PreferExternalManifest`, and then press ENTER.  
5. Right-click `PreferExternalManifest`, and then click Modify.  
6. Enter Value Data 1 and select Decimal.  
7. Click OK. Exit Registry Editor.  

8. Create a text file and [copy and paste](http://198.46.81.216/~danant5/wp-content/uploads/2014/03/manifest.txt).
9. Rename it as program.exe.manifest, then move it to the executable file folder.  
e.g. C:\Program Files (x86)\Adobe