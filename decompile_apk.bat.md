```bat
@echo off
SET apk=%1
SET fname=%apk:.apk=%

ECHO remove previous folder %fname%..
rm -rf fname

ECHO unzip %apk% to folder %fname%..
unzip -q -o %apk% -d %fname%

REM (dex2jar)
mv %fname%\classes.dex classes.dex
call dex2jar-2.0\d2j-dex2jar.bat --force classes.dex

REM (apktool)
call apktool\apktool.bat d -f %apk% -o %fname%

ECHO clean up classes.dex
ECHO move classes.jar to folder %fname%
rm classes.dex
mv classes-dex2jar.jar %fname%\classes.jar

ECHO decompile done.
ECHO output folder.. %fname%\
```