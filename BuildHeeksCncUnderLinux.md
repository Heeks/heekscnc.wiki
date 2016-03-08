( copied from https://code.google.com/archive/p/heekscad/wikis/BuildHeeksCncUnderLinux.wiki )

Requirements

This tutorial assumes you already have installed: * python * wxWidgets (2.8 or 3.0) * OpenCASCADE or OCE (OpenCASCADE Community Edition) * OpenCAMLib (OCL)
Fetch

svn checkout http://libarea.googlecode.com/svn/trunk/ libarea svn checkout http://github.com/danheeks/heekscnc/trunk/ heekscad svn checkout http://github.com/danheeks/heekscnc/trunk/ heekscnc
Build and install
libarea

cd libarea mkdir build cd build cmake .. make sudo make install cd ../..
HeeksCAD

cd heekscad mkdir build cd build cmake .. make sudo make install cd ../..
HeeksCNC

cd heekscnc mkdir build cd build cmake .. make sudo make install cd ../.. 