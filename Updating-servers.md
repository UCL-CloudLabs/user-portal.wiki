## Updating the (staging or production) server to a new OS version:

When logging into an Azure machine with an old OS version, you will be prompted to run `do-release-upgrade`. The process takes around an hour (on an A2 machine) and is fairly straightforward, but will ask you to intervene a few times, especially concerning:

- changes to configuration files for Apache (it should be safe to keep the local configuration, rather than the new version)
- database upgrades

For the latter one, some extra configuration is needed to use the new Postgres version.

### Updating Postgres

During the update, a message similar to this will be displayed:

```
Obsolete major version 9.3                                                                                                              
                                                                                                                                    
The PostgreSQL version 9.3 is obsolete, but the server or client packages are still installed. Please install the latest packages   
(postgresql-9.5 and postgresql-client-9.5) and upgrade the existing  clusters with pg_upgradecluster (see manpage).                 
                                                                                                                                     
Please be aware that the installation of postgresql-9.5 will automatically create a default cluster 9.5/main. If you want to upgrade  
the 9.3/main cluster, you need to remove the already existing 9.5 cluster (pg_dropcluster --stop 9.5 main, see manpage for details).  
                                                                                                                                       
The old server and client packages are no longer supported. After the existing clusters are upgraded, the postgresql-9.3 and          
postgresql-client-9.3 packages should be removed.                                                                                     
                                                                                                                                       
Please see /usr/share/doc/postgresql-common/README.Debian.gz for details.
```

Once the update is complete, the machine will restart. You can then move to the new [Postgres cluster](https://stackoverflow.com/questions/12908205/whats-a-postgresql-cluster-and-how-do-i-create-one) by following the instructions like in [here](https://gist.github.com/johanndt/6436bfad28c86b28f794) (adjusting for the correct new and old versions):

```
# Stop and drop the new automatically created "main" cluster
sudo pg_dropcluster 9.5 main --stop
# Stop the Postgres service
# (I had to do this manually, or the next command failed)
sudo systemctl stop postgresql
# Upgrade the old cluster, ending up with two "main" clusters
# (you can check with `pg_lsclusters`)
sudo pg_upgradecluster 9.3 main
# Remove the old cluster
sudo pg_dropcluster 9.3 main
# Remove the unneeded packages
sudo apt remove postgresql-client-9.3
# This seems to stop all clusters, so we have to restart
sudo pg_ctlcluster 9.5-main start
# (maybe `sudo systemctl postgresql start` would also work for this last step)
```

Postgres should now be updated and working, which you can check with e.g. `sudo -u cloudlabs-wsgi psql -d cloudlabs`.


### Updating the virtual environment
If the OS update installs a new version of Python, Apache will be broken because the old code will no longer work. If this happens, you need to:
- remove the directory holding the old virtual environment (`rm -r venv`)
- reinstall `virtualenv` and recreate the virtual environment
- activate it and install the requirements
- restart Apache

For more information, see the setup instructions in the repository.