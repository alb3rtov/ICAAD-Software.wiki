# Documentation
## Introduction
ICAAD Software is project developed as my final project of my High Studies of Administration of Computing Systems on Network (ASIR). This studies are based in the management of networks and computing systems, are not based in programming or development apps, so the code is not very clear but I'm working on improve and 'clean' the code. As soon as I can, I will upload the whole Python code in the repository.

<hr/>

## Why ICAAD?

The name of this software comes of the acronym **Installation**, **Configuration** and **Administration** of **Active Directory**.

## How this software works

ICAAD uses two programming languages, `Python 3.6` and `PowerShell 5`.
<br>
**Python**, that creates the frontend interface where the users will interact, and **PowerShell**, that creates the backend where the _cmdlets_ will run in the background. Depending on the options selected by the manager, it will execute one `.ps1` script or another.

![ICAAD Working](https://i.imgur.com/8sCbie1.png)

## System Requirements
It has been establised some specific requirements for the use of this software. 
* Operating System: Windows Server 2016 / 2012 R2
* RAM memory: At least 4 GB (_Windows Core versions may be 2 GB_)
* Network adapters: At least 2 network cards.
* Storage (_Optional_): 2 hard drives

In the case of your machine don't meet with all the requirements, the software will notify you that the program **is not be able to run in this computer**.

## Menus and Submenus Scheme

This software includes many options for the basic administration of _Active Directory_. For a good organization of all this options I divided the options depeding on the task. You will find **four main menus**.
* Active Directory Installation
* Active Directory Configuration
* Active Directory Administration
* DNS Configuration

Inside of this main menus, you will find another menus and submenus that include the Active Directory administration options. Here's a scheme of the menus, submenus and options of ICAAD. 

![Directory Scheme](https://i.imgur.com/J3pIamk.png)

## Code Compilation
All the `Python` source code has been compiled using the software [auto py to exe](https://github.com/brentvollebregt/auto-py-to-exe). This software use `pyinstaller` to compile the code. If you want compile the code without any _third party program_ follow the next steps:

* Install _pyinstaller_:
`pip install pyinstaller`

* Compile your program:
`pyinstaller yourprogram.py`

Visit the [pyinstaller website](https://www.pyinstaller.org/) for more information.

The reason because this software has been compiled is because this software, mainly, was developed for Windows Server Core versions (without desktop experience), so **is not necessary install the Python interpreter** to run this software.

## Directory Structure
There is a organization for all the files that includes this software. The main directory includes three directories and three executables files `.py` or `.exe`.

<p align="center">
<img src="https://i.imgur.com/72HoXzJ.png" alt="Main Directory" width="190"/>
<img src="https://i.imgur.com/YhrqG72.png" alt="Main Directory" width="190"/>
</p>

The another directories contain images, another executables files and the `.ps1` scripts.

## GUI and CMD versions
In the first stages of development of this project it only developed the **CMD Version**, because the _Operating Systems_ which was focus were **Windows Server Core versions**, but, later I decided to develop another versions for those users that prefer a graphical layer instead of the CMD console.

* CMD Version: Creates a numerical menu that shows in the CMD. The only inputs that the manager have to do will be the number of the menu or the option that he want to use and the parameters that the _cmdlets_ need to be completed to be executed.

<br/>

<p align="center">
<img src="https://i.imgur.com/3cfgK0b.png" alt="CMD Version" width="525"/>
</p>

<br/>


* GUI Version: Use `Tkinter` to create the graphic interface. The manger only inputs (with keyboard) that have to do the manager were to complete the _cmdlets_ of **PowerShell**.

<br/>
<p align="center">
<img src="https://i.imgur.com/nsRCk6p.png" alt="GUI Version" width="525"/>
</p>

## More information
There's a video where you can check how work this software in a Windows Server 2016.

<iframe width="560" height="315" src="https://www.youtube.com/embed/0CQ4s1rVH4M" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

If you want to check de complete documentation file go [here](https://informaticaenuno.files.wordpress.com/2019/02/documentacion-icaad-software.pdf) _(This documentation is in **Spanish**)_