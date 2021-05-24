The e1039-Sofware follows the Fun4All ROOT-based framework. This framework was developed by the PHENIX experiment and is current used (and a bit modernized) by the SPhenix experiment.

Here are some useful references:
- [Fun4All tutorials](https://github.com/eic/fun4all_tutorials)
- [sPHENIX software references](https://wiki.bnl.gov/sPHENIX/index.php/Software)

The e1039-Software has two repositories
- [e1039-core](https://github.com/DarkQuest-FNAL/e1039-core), that contains the core libraries (where you would modify tracking modules, clustering, etc.)
- [e1039-analysis](https://github.com/DarkQuest-FNAL/DarkQuest/tree/master/e1039-analysis), that contains analysis modules (where you would write modules to analysis signal, background - offline reconstruction).

The official e1039 repositories are here:
- [e1039-core](https://github.com/E1039-Collaboration/e1039-core)
- [e1039-analysis](https://github.com/E1039-Collaboration/e1039-analysis)

# Getting started (in spinquest cluster)

## Installing e1039-core

For e0139-core you can install and build your own repository (we recommend you clone the repo and make a git branch if you are going to make a modifications):
```
# make directory in your home dir
cd 
mkdir mye1039

# clone repo
git clone git@github.com:DarkQuest-FNAL/e1039-core.git

# build
cd /path/to/directory_where_you_download_e1039-core
./script/setup-install.sh auto
source ../core-inst/this-e1039.sh
./build.sh
```

or, you can work with the installed repositories in Yongbin or Cristina's spaces, if you do not want to install your own.

## Setting up e1039-core

Once e1039-core is installed
