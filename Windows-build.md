## How to build HeeksCNC for Windows

First build HeeksCAD
https://github.com/Heeks/heekscad/wiki/Windows-build

Checkout heekscnc source code. I use TortoiseSVN like with HeeksCAD. URL: http://github.com/danheeks/heekscad The Checkout to directory: C:\dev\heekscnc

Open "C:\Dev\heekscnc\trunk\src\HeeksCAD VC2008.sln" with Visual Studio 2008. Change configuration to "Unicode Release"

Press "Build Solution"

If it builds OK, press "Start without Debugging"