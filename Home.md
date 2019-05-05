Welcome to the gamsmemory wiki!

# GAMS Memory Analysis Tool

* [Description](https://github.com/uwe-schneider/gamsmemory/wiki#description)
* [General Instructions](https://github.com/uwe-schneider/gamsmemory/wiki#general-instructions)

***

Other GAMS interfaces

| [GAMS2Gnuplot](https://github.com/uwe-schneider/gnuplotxyz/wiki#gnuplotxyzgms) | [GAMS2Shademap](https://github.com/uwe-schneider/gams2shademap/wiki#gams-to-shademap)  | [GAMS2Powerpoint](https://github.com/uwe-schneider/gams2powerpoint/wiki#gams-to-gnuplotshademap-to-powerpoint)  | [GAMS2GAMS](https://github.com/uwe-schneider/gams2gams/wiki#a-gams-utility-to-write-gams-data-to-external-files)  | [GAMS Memory](https://github.com/uwe-schneider/gamsmemory/wiki#gams-memory-analysis-tool) |
|:-:|---|---|---|---|

***

## Description

This GAMS add-on ranks GAMS items (parameters, variables, equations, sets) from highest to lowest memory occupation.
This information can be used to check whether parameters, equations, variables are conditioned correctly.
It can also help in deciding whether to kill GAMS items. 


## General Instructions

1. insert the following statement within a GAMS program; i.e. where you want to create a memory ranking

`option dmpsym;` 

2. run the associated GAMS program

3. copy this file ([0_memory.gms](https://raw.githubusercontent.com/uwe-schneider/gamsmemory/master/0_memory.gms)) to your GAMS project and open it in editor, i.e. in GAMSIDE

4. enter/replace the correct name in the following statement 

`$setglobal list_file_name <filename stem>`

where filename stem refers to the name of the file (without extension) which was run in 2.

5. run 0_memory.gms

6. open 0_memory.lst and search for the displayed parameters




 