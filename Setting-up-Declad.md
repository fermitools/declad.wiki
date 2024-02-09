# Setting up Declad

## Overview

To run a declad instance, you will need:
* an account to run the service under
* the software and dependencies
* A suitable credential (like an x509 service/host certificate, or a refreshed Scitoken via the Managed token service) for authentication
* a working rucio installation with suitable client configuration file 
* a working metacat installation with suitable client configuration
* a cron job or similar to refresh metacat tokens
* a declad config file

This document will describe each of these in more detail

## An account

You will probably run this service under a custom account name, and configure the system  in a directory in the home account.  

Here at Fermilab we tend to use, for an experiment named "hypot" either the "hypotpro" or "hypotraw" account.

As an account who can sudo, do:
sudo useradd accountname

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

## create a "custom" directory
somewhere you're putting such things make a "custom" directory, and copy the custom/dune.py from the

## Create a start.sh

Now you want a start script to start your service; it needs to access your spack area or virtualenv to find
the software, and set the environment variables to acces the rucio and metacat instances, something like:

<pre>
#!/bin/sh

# find the software
# . /path/to/virtualenv/activate
#
# or
# . /path/to/spack/setup-env.sh
# spack load declad

export METACAT_SERVER_URL=https://metacat.server:port/instance/app
export PYTHONPATH=/path/to/custom:$PYTHONPATH
export RUCIO_HOME=/path/to/rucio_config
export PATH=/path/to/declad/clone:$PATH

nohup declad.py -dc declad_config.yaml  < /dev/null > logs/nohup.out 2>&1 &
echo $! > logs/declad.pid
</pre>

## cronjob to refresh metacat authentication

create a script  metacat_refresh.sh
<pre>
export METACAT_SERVER_URL=https://metacat.server:port/instance/app
export METACAT_SAUTH_ERVER_URL=https://metacat.auth.server:port/instance/app
metacat auth login --cert /path/to/x509/cert  --key /path/to/x509/key service-username
</pre>

And a cron entry for the refresh, and probably an entry to start the service
<pre>
* * * * 0 /path/to/metacat_refresh.sh
@reoobt /path/to/metacat_refresh.sh; /path/to/start.sh
</pre>

## configure declad_config.yaml

### for xrootd remote drobpox

<pre>

# Format of Declad config file as concluded from perusing sources.

debug_enabled: true/false
default_category:
destination_root_path:
destination_server:
source_root_path:
source_server: 
create_dirs_command_template:
copy_command_template:
download_command_template:
delete_command_template:
quarrantine_location:

history_db: (history.sqlite)
interval: (30)
timeout: (30)
lowercase_meta_names: (False)
max_movers: (10)
metacat_dataset: (for custom/dune.py) 
keep_interval: (24*3600)
low_water_mark: 
stagger: (0.2)
metacat_url:
meta_suffix: (.json)
rel_path_function: 
# rel_path_pattern: 

prefix:
site_title: (Declaration Daemon)

#logging
log:
error:

rucio:
  dataset_did_template:
  declare_to_rucio: (True)
  target_rses: [list]
  drop_rse: 
  
samweb:
  user:
  url:
  cert:
  key:

scanner:
  type:
  replace_location:
  parse_re: 
  filename_patterns:
  filename_pattern:

web_gui:
  site_title:
  prefix:
  port: (8080)

#graphite:
#        host: filer-carbon.cern.ch
#        port: 2004
#        namespace: fts.protodune.np04-srv-024-hd5 
#        interval: 10
#        bin: 60

</pre>

### for local directory dropbox

<pre>

# Format of Declad config file as concluded from perusing sources.

debug_enabled: true/false
default_category:
destination_root_path:
destination_server:
source_root_path:
source_server: 
create_dirs_command_template:
copy_command_template:
download_command_template:
delete_command_template:
quarrantine_location:

metacat_dataset: (for custom/dune.py)
history_db: (history.sqlite)
interval: (30)
timeout: (30)
lowercase_meta_names: (False)
max_movers: (10)
keep_interval: (24*3600)
low_water_mark: 
stagger: (0.2)
metacat_url:
meta_suffix: (.json)
rel_path_function: 
# rel_path_pattern: 

prefix:
site_title: (Declaration Daemon)

#logging
log:
error:

rucio:
  dataset_did_template:
  declare_to_rucio: (True)
  target_rses: [list]
  drop_rse: 
  
samweb:
  user:
  url:
  cert:
  key:

scanner:
  type:
  replace_location:
  parse_re: 
  filename_patterns:
  filename_pattern:

web_gui:
  site_title:
  prefix:
  port: (8080)

#graphite:
#        host: filer-carbon.cern.ch
#        port: 2004
#        namespace: fts.protodune.np04-srv-024-hd5 
#        interval: 10
#        bin: 60

</pre>