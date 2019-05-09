This page is intended for the use of some of my colleagues in May 2019. The information may become out of date beyond that point in time. 

There is an order of operations for installing Eirene on you computer. 
1. Get a working command-line terminal. 
2. Get Julia.
3. Get Eirene. 

## Get a working command-line terminal

If you're running Mac OSX, then you have a terminal program called "Terminal". This is typically also true if you're using Linux.

If you're running Windows, then there are a couple of options. If you're running anything newer than Windows 7 then you probably want to use the Microsoft-developed tool PowerShell. The documentation, including installation instructions, is [here.](https://docs.microsoft.com/en-us/powershell/#pivot=main&panel=getstarted) Alternatively, if you're using Windows but you want a command-line system that is more like Mac/Linux, then install [MinGW](http://mingw.org/) or [Cygwin.](https://www.cygwin.com/)

## Get Julia

I'm using Julia 1.1.0. I recommend getting this version because if you use a different version then you may run into issues I don't know about. 

You'll want to consult these [installation instructions](https://julialang.org/downloads/platform.html). If you have a package manager like Chocolatey, Homebrew or APT then you may be tempted to use it to install Julia. These package managers might not give you an up-to-date version of Julia, so double check that you're installing 1.1.0 if you use these. 

If you're not using a package manager, the download you need is [on this page.](https://julialang.org/downloads/)

## Get Eirene

In order to get Eirene, you need to install its dependencies first. For whatever reason, this process is finnicky. 

I recreated the installation process on a virtual machine running Fedora and kept track of what I needed to do. Your installation process may be similar to this one. I suggest you follow along and see if the errors you're getting are similar to mine. I could have recommended you install beforehand HDF5, ARPACK and the OpenBLAS development libraries, since those are what I ended up needing. If you use a package manager, installing those should be easy. However, if you don't use a package manager, then I suggest you confirm that you actually need all of these things first. 

### First pass

Open your terminal and run a Julia interactive session. On Mac and Linux you do this by typing `julia` into your terminal. 

You should see `julia>` at the bottom of your screen. Type `]` to switch to Julia's package manager. You should now see `(v1.1) pkg>` at the bottom of your screen. If you want to return to the Julia session you can just press backspace. 

Now, type `add https://github.com/lachrimae/Eirene.jl` and press return to install the bugfixed version of Eirene that I am hosting here. If there are no error messages then you're good to go. But there are probably error messages, in which case, keep reading. 

### Fix the dependencies

The first error message I saw had to do with a package called HDF5. I installed it using my OS package manager (DNF). If you can't do that, [download it here.](https://www.hdfgroup.org/downloads/hdf5)

Then I returned to Julia's package manager and typed `build HDF5`. This worked. 

Then I went back to the interactive session and typed `using Eirene`. This did not work, and the error this time was about Plotly. 

I went back to Julia's package manager and typed `build Plotly`. This worked. 

Then I typed `using Eirene` again in the interactive session. The error had to do with MultivariateStats. 

I went back to Julia's package manager and typed `build MultivariateStats`. This did not work, and the error was about a library called Arpack. 

I tried `build Arpack`, which did not work. 

Then I used my OS package manager (DNF) to install arpack, arpack-static and arpack-devel. If you use a different package manager then these packages may have other names. At each stage, I tried to `build Arpack` and was unsuccessful. In order to finally `build Arpack` I had to install a package labelled openblas-devel. I am not sure whether arpack-static or arpack-devel were actually necessary, so once you are sure you have arpack I suggest you try to install openblas-devel. You can get Arpack [here](https://www.caam.rice.edu/software/ARPACK/), and openblas [here.](https://www.openblas.net/) Note that I had openblas installed already, but needed in addition the development libraries listed under openblas-devel in DNF. There may be an additional process if you're installing openblas from source to make the libraries available in this way. 

Finally I was able to do `build Arpack` in Julia's package manager.

### Actually install Eirene 

At this point, `using Eirene` worked. Note that your first successful `using Eirene` command may take a long time to run, since it is compiling all of the code. 

