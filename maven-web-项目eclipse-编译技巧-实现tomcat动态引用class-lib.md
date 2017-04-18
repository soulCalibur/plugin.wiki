
::建立d:develop链接目录，指向远程的目标服务器上的e盘的对应目录。
::mklink /d d:\develop \\138.20.1.141\e$\develop
* 
mklink /d src\main\webapp\classes ..\..\..\target\classes
mklink /d src\main\webapp\WEB-INF\lib ..\..\..\..\target\lib
call mvn clean package -U
cd target
WinRAR x sns-api.zip
mkdir lib
xcopy /s /e /i /y sns-api\WEB-INF\lib\* lib
