
### Generate dotnet resources files from text files
add text files language in generate all.bat

```java
@echo off
echo.
ResGen.exe ar.resources.txt ar.resources
echo.

@echo off
echo.
ResGen.exe en.resources.txt en.resources
echo.

@echo off
echo.
ResGen.exe fr.resources.txt fr.resources
echo.

pause

```


example input:
ar.resources.txt
en.resources.txt
fr.resources.txt

output:
ar.resources
en.resources
fr.resources