This page is intended for the use of some of my colleagues in May 2019. The information may become out of date beyond that point in time. In particular, there is currently a bug in the official version of Eirene which I have removed in the version I am suggesting you download. 

The process of installing Eirene will probably involve some troubleshooting for you. The official documentation notes that it's common to run into problems. I suggest reading this guide in case you run into the same problems that I ran into. You may still need to do some of your own troubleshooting, however I have written this guide with the intent of pre-solving some of the problems that will arise, especially for someone new to the command-line. I hope that you find this helpful. 

## Get a working command-line terminal

If you're running Mac OSX, then you have a terminal program called "Terminal". This is typically also true if you're using Linux.

If you're running Windows, then there are a couple of options. If you're running Windows 7 or newer, then you probably want to use the Microsoft-developed tool PowerShell. The documentation, including installation instructions, is [here.](https://docs.microsoft.com/en-us/powershell/#pivot=main&panel=getstarted) Alternatively, if you have an older version of Windows or you want a command-line system that is more like Mac/Linux, then install [MinGW](http://mingw.org/) or [Cygwin.](https://www.cygwin.com/)

You may want to install [Chocolatey](https://chocolatey.org/) if you're on Windows or [Homebrew](https://brew.sh/) on Mac. These are package managers that will make installing some things much easier. 

## Get Julia

I'm using Julia 1.1.0. I recommend getting this version because if you use a different version then you may run into issues I don't know about. 

You'll want to consult these [installation instructions](https://julialang.org/downloads/platform.html). You may be tempted to use a package manager to install Julia. I suggest you don't. First, these package managers might not give you an up-to-date version of Julia. Second, there have been problems reported in the past with using custom-compiled versions of Julia instead of the official binaries, affecting one of the libraries needed to install Eirene. Package managers often give you a custom-compiled binary.

If you're not using a package manager, the download you need is [on this page.](https://julialang.org/downloads/) Keep track of what directory Julia gets installed to, especially if you're using Windows.

It has been reported to me that if you're using Windows, Julia may not be on your "path" when it installs. That means that your terminal will not be able to access it automatically. I'll describe that in the next section. 

## Get Eirene

In order to get Eirene, you need to install its dependencies first. For whatever reason, this process is finnicky. 

I recreated the installation process on a virtual machine running Fedora and kept track of what I needed to do. Your installation process may be similar to this one, especially on Mac/Linux, but if you're using a different system then things might be different. I suggest you follow along and see if the errors you're getting are similar to the errors I got, in which case you can apply the solutions I applied. 

I could have recommended you install beforehand HDF5, ARPACK and the OpenBLAS development libraries, since those are what I ended up needing. If you use a package manager, installing those should be easy, so maybe go ahead and do that. However, if you don't use a package manager, then I suggest you install only what you need to. 

### First pass

Open your terminal and run a Julia interactive session. On Mac and Linux you do this by typing `julia` into your terminal. You'll have to look up the process for Windows. It will depend on the terminal system you're using. If Julia did not add itself to the path, then your terminal will not recognize Julia, and will raise an error. You need to add it to the path. Again, the process for this this will depend on the terminal system you're using. You'll have to look it up. 

Once you have launched the Julia interactive session, you should see `julia>` at the bottom of your screen. Type `]` to switch to Julia's package manager. You should now see `(v1.1) pkg>` at the bottom of your screen. If you want to return to the Julia interactive session you can just press backspace. Type `update` and press return. Then press backspace and type `exit()` to close the interactive session. Then open up the session again. This allows the updates to take hold properly. 

Now, go back to the Julia package manager and type `add https://github.com/lachrimae/Eirene.jl`. This installs the bugfixed version of Eirene that I am hosting here. Then return to the interactive session and type `using Eirene`. If there are no error messages then you're good to go. But there are probably error messages, in which case, keep reading. 

### Fix the dependencies

Here I have recorded all of the errors I saw, in case they are the errors you will be seeing.

The first error message I saw had to do with a package called HDF5. I installed it using my OS package manager (DNF). If you can't do that, [download it here.](https://www.hdfgroup.org/downloads/hdf5)

Then I returned to Julia's package manager and typed `build HDF5`. This worked. 

Then I went back to the interactive session and typed `using Eirene`. This did not work, and the error this time was about Plotly. 

I went back to Julia's package manager and typed `build Plotly`. This worked. 

Then I typed `using Eirene` again in the interactive session. The error had to do with MultivariateStats. 

I went back to Julia's package manager and typed `build MultivariateStats`. This did not work, and the error was about a library called Arpack. 

I tried `build Arpack`, which did not work. 

Then I used my OS package manager (DNF) to install `arpack`, `arpack-static` and `arpack-devel`. If you use a different package manager then these packages may have other names. At each stage, I tried to `build Arpack` and was unsuccessful. In order to finally `build Arpack` I had to install a package labelled `openblas-devel`. I am not sure whether `arpack-static` or `arpack-devel` were actually necessary, so once you are sure you have core ARPACK installed, I suggest you install only `openblas-devel` and then try to `build Arpack`. You can get ARPACK [here](https://www.caam.rice.edu/software/ARPACK/), and OpenBLAS [here.](https://www.openblas.net/) Note that I had OpenBLAS installed already, but needed in addition the development libraries listed under `openblas-devel` in DNF. There may be an additional process if you're installing OpenBLAS from source to make the libraries available in this way. On the other hand, I don't think I needed to install anything other than the core OpenBLAS libraries on the computer I actually use, running Manjaro with the Pacman package manager. 

Finally I was able to do `build Arpack` in Julia's package manager.

### Actually install Eirene 

At this point, `using Eirene` worked. Note that your first successful `using Eirene` command may take a long time to run, since it is compiling all of the code. 

Now, in order to verify that everything is working for you, I suggest you try the example [given by the creators of Eirene.](https://github.com/Eetion/Eirene.jl)

In particular, if you can run everything but the final line (`plotclassrep_pjs(C,dim=1,class=1)`), that is a sign that either you have installed a version of Eirene other than the one I'm hosting here, or that the bugfix does not work on your system for some reason. If it's the latter issue, please get in touch with me. 