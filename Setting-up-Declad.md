# Setting up Declad

## Overview

To run a declad instance, you will need:
* the software and dependencies
* A suitable credential (like an x509 service/host certificate) for authentication
* a working rucio installation with sutiable client configuration file 
* a working metacat installation with suitable client configuration
* a cron job or similar to refresh metacat tokens
* a declad config file

This document will describe each of these in more detail

## Instaling the software

At the moment, the preferred way to install declad is with Spack and the recipes in the fermi SCD_Recpies repository.
However, the dependencies are all Python, and so one could install them all in a virtualenv, or with pip install --user.

### Installing with Spack

wget bootstrap
./bootstrap /someplace/packages
. someplace/packages/setup-env.sh
. spack install declad

### Installing with a virtualenv/or with pip install --user

if using virtualenv, first do a python -m venv /someplace/venvs/ and activate the environment.
if not using virutalenv, do `pip install --user` instead of just `pip install`, below.

Then pip install the dependencies:
* webpie
* metacat
* rucio-clients
* py-jinja2

And if you need SAM support, you will need to put up sam-web-client as well, which is not currently directly pip-installable. 
you can git clone https://cdcvs.fnal.gov/projects/sam-web-client, and symlink the samweb_client subdirectory under site-packages
in your your virtualenv, ( or under $HOME/.local if you're doing pip install --user) 

Similarly, the declad itself isn't currently pip-installable, you can clone it from github and put it in 
site_packages as well.

### create a "custom" directory
somewhere you're putting such things make a "custom" directory, and copy the custom/dune.py from the

### Create a start.sh

Now you want a start script to start your service; it needs to access your spack area or virtualenv to find
the software, and set the environment variables to acces the rucio and metacat instances, something like:

<pre>
#!/bin/sh

case "x$0" in
x/*) here=$(dirname $0) ;;
x*)  here=$(dirname "$PWD/$0") ;;
esac
cd $here

# find the software
# . /path/to/virtualenv/activate
#
# or
# . /path/to/spack/setup-env.sh
# spack load declad

# add current to PYTHONPATH for custom
export METACAT_SERVER_URL=https://metacat.server:port/instance/app
export PYTHONPATH=/path/to/custom:$PYTHONPATH
export RUCIO_HOME=/path/to/rucio_config
export PATH=/path/to/declad/clone:$PATH

nohup declad.py -dc declad_config.yaml  < /dev/null > logs/nohup.out 2>&1 &
echo $! > logs/declad.pid
</pre>

### configure declad_config.yaml

#### for xrootd remote drobpox

(Lots more to say here -- line by line of config)

#### for local directory dropbox

(Lots more to say here.)