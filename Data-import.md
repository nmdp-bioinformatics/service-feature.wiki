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
