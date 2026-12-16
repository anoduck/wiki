```text
#  _   ___   __
# | | | \ \ / /
# | |_| |\ V /
#  \__,_| \_/
```

Uv: The super fast package manager for Python
==============================================

Uv is a package manager for Python written in Rust, and because it is written in Rust means it is really fast.

There are many features about Uv that make it a distinct product for developers when compared amongst other 
solutions. Before going over those features it is best advised to provide this little disclaimer:

> I have been programming python for several years, but do not claim to have mastered it by any measure. I would consider
> myself a novice still after many years. 

### UV Feature Comparison Chart

|  Program   |      Virt Env Mgmt      |  User Pkg Mgmt  | Dependency Res. | Project Mgmt | Python Version Mgmt |
| :--------: | :---------------------: | :-------------: | :-------------: | :----------: | :-----------------: |
|    Pipx    | Internal / Self Managed | Primary Feature |       Yes       |      No      |         No          |
| VirtualEnv |     Primary Feature     |       No        |       No        |      No      |     Not Really      |
|    Tox*    |     Primary Feature     |       No        |       No        |     Yes      |         Yes         |
|   Pipenv   |     Primary Feature     |       No        |       Yes       |     Yes      |         No          |
|   Pyenv    |     Primary Feature     |       No        |       No        |      No      |         No          |
|     UV     |           Yes           |       Yes       |       Yes       |     Yes      |         Yes         |
|   Poetry   |           Yes           |       No        |       Yes       |     Yes      |         Yes         |

(*) Tox integrates with UV. 

If your not a python programmer, than it will still benefit you to familiarize yourself with UV, because it provides
a means to conviently install and manage python programs in userspace without needing root permission or tampering
with your system libraries. So, we will start our tutorial of using UV with installing packages in userland.

### Acquiring and Setting up UV

There are several ways to install UV on your system. How you install UV will also effect the version of UV
you will run and how you will manage keeping UV up to date. We will cover the two scenarios which are more
likely to provide the solution you are looking for.

#### Installing UV from the standalone installer

The standalone installer is a simple script that you fetch using `curl` and run using `sh` in a single command
executed in the terminal.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

It will install the newest release of UV and enable the user to upgrade uv with the `uv self update` command. 

#### Install UV from your package manager

The other reccommended way to install UV is through your distributions package manager. When installed through
your distributions package manager, you will not be able to update UV with the `uv self update` command and
will have to rely on your systems package manager to keep it up to date.

```bash
sudo apt install uv
#or
sudo apk add uv
#or
sudo pkg_add -U uv
```

I am uncertain about the package name in Debian, so users might want to check that before attempting it.

### Setting up UV for use

> [!info] Deprecated
> Older versions of `uv` required the user to choose what python `uv` was to use.

In the past, `uv` would require the user to select which distribution of python `uv` was to use, and whether
it should use the system's python version of download a local version of python for use. The correct answer
would normally be to use the system's distribution of python by default. After which, you can also change to
which ever distribution of python you prefer, because python version management is a feature provided by UV.

### Using UV in Userspace

Once UV is installed, the first thing to know about using UV in userspace is true about using pipx in userspace,
it cannot install libraries and is limited to programs.

Managing programs in userspace is done with the `uv tool` command. 
* Installing packages is done with `uv tool install $PACKAGE`
* upgrading is `uv tool upgrade $PACKAGE`
* uninstalling is `uv tool uninstall $PACKAGE`
* listing installed packages is `uv tool list`
* and you can run the package with `uv tool run $PACKAGE` 

#### The UVX shortcut

Just as a matter of convenience, there is also the `uvx` command. This command will download and run the most
recent version of the desired program at first invocation. Afterward, it will use whichever version is readily
available in cache. Which saves you between one or two commands on the command line.

```bash
uvx pycowsay "UVX Rocks"
Installed 1 package in 36ms
  \   ^__^

  ---------
< UVX Rocks >
  ---------
   \   ^__^
    \  (oo)\_______
       (__)\       )\/\
           ||----w |
           ||     ||
```

### Python Version Management with UV

It is not purpose of this page to go into python version management in deep detail, but a light overview on
how to do so with UV is in order. 

* Available versions of python can be listed with `uv python list`
* A new version of python can be installed with `uv python install $VERSION`
* That new version can the be selected with `uv python pin $VERSION`
* That version can also be upgraded with `uv python upgrade $VERSION`

### Project Management with UV

UV excels at project management, because it handles several important tasks for the developer and performs
them seemlessly. To better understand this we will walk through the creation of an example project. 

> [!hint] UV version differ
> On Linux, version 0.13.16, the creation of a uv project occurs without the need of an additional flag, but on OpenBSD this
> additional flag is required. The flag is `--no-workspace`

After creating an empty directory where your project is going to reside, you will then issue the `uv init`
command. Once you have issued this command, you will notice UV has already setup a directory structure that is
condusive for developement.

```bash
tree
.
├── pyproject.toml
├── README.md
└── src
    └── uv_example_project
        └── __init__.py
```

Next thing you will want to do is add the library dependencies of your project so you can start to use them
for developement. This is easily done with `uv add $DEPENDENCY`, which will add the dependency to the
`pyproject.toml` file located in the folder of your directory.

Once you are done adding your dependencies, the next thing you will want to do is actually install them into
the virtual environment you will be developing your project in. This is done with the `uv install` command, it
will create the virtual environment for you automatically, and then install the dependencies you just add to
the project into that virtual environment for use. When you are ready to use your virtual environment, you can
spawn a shell in it with `uv shell`.

### Fin

For more information on `uv` checkout the project page at [UV Docs](https://docs.astral.sh/uv/)

