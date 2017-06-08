The source code repository contains a mysql data import script that loads loci from IMGT/HLA nomenclature version 3.18.0 (as hosted at gl.nmdp.org, e.g. https://gl.nmdp.org/imgt-hla/3.18.0/locus/0) and the Sequence Ontology as terms (e.g. http://purl.obolibrary.org/obo/SO:0000000).

The source code repository also contains a [perl script](https://github.com/nmdp-bioinformatics/service-feature/blob/master/perl/mk_requests) that extracts the sequence features from the IMGT/HLA [hla.xml file](ftp://ftp.ebi.ac.uk/pub/databases/ipd/imgt/hla/xml) and registers them against the service.

To create the required database tables in `feature` database on host `featuredb` and populate run the following mysql commands.
```
mysql -u root -p -h featuredb feature < service-jdbi/src/main/sql/mysql-drop.sql
mysql -u root -p -h featuredb feature < service-jdbi/src/main/sql/mysql-create.sql
mysql -u root -p -h featuredb feature < service-jdbi/src/main/sql/mysql-load-imgt-hla.sql
mysql -u root -p -h featuredb feature < service-jdbi/src/main/sql/mysql-load-hgnc.sql
mysql -u root -p -h featuredb feature < service-jdbi/src/main/sql/mysql-load-sequence-ontology.sql 

```
***
## For Developers

Before you import the data you must have the feature service up and running. For instructions on how to get the service up and running refer to the [Docker Depolyment](https://github.com/nmdp-bioinformatics/service-feature/wiki/Docker-Deployment) page. 

* The phpMyAdmin interface is should then be available on port 8080
  * http://localhost:8080

**Note:** If you are not able to access the phpMyAdmin interface you likely need to re-map the ports in your docker-compose-dev.yml file. This file can be found inside your docker directory.

Open the file and look for:
```
phpmyadmin:
  image: phpmyadmin/phpmyadmin
  container_name: myadmin
  environment:
   - PMA_ARBITRARY=1
     PMA_HOST=featuredb
  restart: always
  ports:
   - 8080:8080
  links:
  - featuredb:db
```
in the ports section truncate the host's port to be just 80. It should look like this 
```
ports:
 - 8080:80
```
You should then be able to access the phpMyAdmin interface on port 8080. You will be prompted for a login.

The username = root  
The password = supersecretpwd

Once logged in you will see the phpMyAdmin interface. You must click on ```feature``` seen in the sidebar on the left before you are able to import any data.

Importing files from here is really simple. Find the folder containing the sql files to import. They can be found here ```service-feature/service-jdbi/src/main/sql/``` and drag the files into the phpMyAdmin window in the same order as seen in the above mysql commands.




