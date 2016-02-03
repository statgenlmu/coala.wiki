Installing _coala_
==================

The current stable version of _coala_ can be installed from CRAN using

```R
install.packages("coala")
```

Alternatively, you can install the current development version from GitHub
using

```R
devtools::install_github("statgenlmu/coala")
```

this requires that the _devtools_ package is installed. _Coala_ follows a continuous integration approach, so that the master brach of its GitHub repository should always contain a usable version.


Installing additional Simulators
================================
The simulator _scrm_ should work out-of-the-box. The others have to be installed.

_ms_
----
_Coala_ can use the simulator _ms_. It is included in the CRAN package _phyclust_, which can be installed with

```R
install.packages("phyclust")
activate_ms()
```

Once _phyclust_ is installed, _coala_ should detect it automatically, so that no further calls to `activate_ms` are needed. However, _coala_ will by default prefer _scrm_ to _ms_, because the first does not require temporary files. Raise _ms_' priority to change that:

```
activate_ms(priority = 500)
```

When doing so, make sure that there is enough free space on `tempdir()` for all temporary files and consider using a tempdir that resides in memory instead of on disc. On modern Linux systems, this can be done by starting R with

```bash
TMPDIR=/dev/shm R
```


_msms_
------
If you want to simulate selection, you need to install [_msms_](http://www.mabs.at/ewing/msms/index.shtml). 
You need to install _Java_ on your system. Then you need to download the [jar file](http://www.mabs.at/ewing/msms/msms3.2rc-b163.jar). _Coala_ can do the latter for you, so that a 

```R
activate_msms(download = TRUE)
```

should suffice to use it if _Java_ is installed correctly.



_seq-gen_
---------
_Coala_ uses [_seq-gen_](http://tree.bio.ed.ac.uk/software/seqgen/) to simulate finite-site mutation models. On Debian based systems (e.g. Debian, Ubuntu, Linux Mint), it can be installed from the official repos using

```bash
apt-get install seq-gen
```

_Coala_ should detect it automatically after R is restarted.

On other systems, download and extract its [last version](http://tree.bio.ed.ac.uk/download.html?name=seqgen&id=85&num=1). Compile it according to the instructions in the package. On Unix systems, you can
just execute

```bash
cd source
make
```

You need to provide the path to the created `seq-gen` binary:

```R
activate_seqgen("path/to/seqgen/source/seq-gen")
```


Installing additional Summary Statistics
========================================
Some summary statistics also need aditional software to be installed. The ones not listed here should always work. 

__iHH__
-------
_Coala_ relies on the [R package _rehh_](https://cran.r-project.org/package=rehh) to calculate _iHH_ and _iHS_. Install it prior to adding _sumstat_ihh_ to a model:

```R
install.packages("rehh")
```


__Omega__
---------
Coala employs [__OmegaPlus__](http://sco.h-its.org/exelixis/web/software/omegaplus/index.html) to calculate the Omega statistic. To install it, please follow the instructions on the website and in the package. You then need to provide the path to the binary as `binary` argument of `sumstat_omega`.

