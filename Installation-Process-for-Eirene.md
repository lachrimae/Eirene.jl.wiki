This page is intended for the use of members of Dalhousie University in May 2019. The information may become out of date beyond that point in time. 

There is an order of operations for installing Eirene on you computer. 
1. Get a working command-line terminal. 
2. Get Julia.
3. Get Eirene. 

## Get a working command-line terminal. 

If you're running Mac OSX, then you have a terminal program called "Terminal". This is typically also true if you're using Linux.

If you're running Windows, then there are a couple of options. If you're running anything newer than Windows 7 then you probably want to use the Microsoft-developed tool PowerShell. The documentation, including installation instructions, is [here.](https://docs.microsoft.com/en-us/powershell/#pivot=main&panel=getstarted) Alternatively, if you're using Windows but you want a command-line system that is more like Mac/Linux, then install [MinGW](http://mingw.org/) or [Cygwin.](https://www.cygwin.com/)

## Get Julia. 

I'm using Julia 1.1.0. I recommend getting this version because if you use a different version then you may run into issues I don't know about. 

You'll want to consult these [installation instructions](https://julialang.org/downloads/platform.html). If you have a package manager like Chocolatey, Homebrew or APT then you may be tempted to use it to install Julia. These package managers might not give you an up-to-date version of Julia, so double check that you're installing 1.1.0 if you use these. 

If you're not using a package manager, the download you need is [on this page.](https://julialang.org/downloads/)

## Get Eirene.

In order to get Eirene, you need to install its dependencies first. For whatever reason, this process is a little bit finnicky. 

### First pass.

Open your terminal and run a Julia interactive session. On Mac and Linux you do this by typing `julia` into your terminal.

You should see `julia>` at the bottom of your screen. Type `]` to switch to the package manager. You should now see `(v1.1) pkg>` at the bottom of your screen. 

Now, type `add https://github.com/lachrimae/Eirene.jl` and press return to install the bugfixed version of Eirene that I am hosting here. If there are no error messages then you're good to go. However, if your experience is like mine then it did not work. 

### Fix the dependencies. 
I recreated the installation process on a Linux virtual machine. Your experience will probably go similarly to this. 

### Actually install Eirene. 