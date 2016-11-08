# Upgrade to version 5

To upgrade from version 4.x of the SMP to version 5.x of the SMP, please consider the following aspects:

  * Version 5 of the SMP server requires Java 8 both for development as well as for runtime. That means that also at least Tomcat 7 is recommended for execution.
  * When using the `sql` backend, another table must be added to the database. For MySQL, use the following DDL:
  
 ```sql
DROP TABLE IF EXISTS `smp_bce`;
CREATE TABLE `smp_bce` (
  `id` varchar(45) NOT NULL COMMENT 'Internal ID',
  `pid` varchar(255) NOT NULL COMMENT 'Participant/Business ID',
  `name` text NOT NULL COMMENT 'Entity name',
  `country` varchar(3) NOT NULL COMMENT 'Country code',
  `geoinfo` text COMMENT 'Geographical information',
  `identifiers` text COMMENT 'Additional identifiers',
  `websites` text COMMENT 'Website URIs',
  `contacts` text COMMENT 'Contact information',
  `addon` longtext COMMENT 'Additional information',
  `regdate` date DEFAULT NULL COMMENT 'Registration date',
  PRIMARY KEY (`id`),
  KEY `FK_pid` (`pid`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1 COMMENT='SMP Business Card Entitiy';
```

  * There are a couple of new [[Configuration]] items in version 5 which may require customization. For all configuration items sensible default values are used so there is usually no need to change anything. See [[Configuration]] for all the details.
    * **`smp.truststore.path`**: The classpath - relative to the project - where the Java trust store (of type JKS) with the public certificates of the SMLs to communicate with are contained. This property is optional. If no trust store path is provided, the SML client caller trusts all SML https certificates.
    * **`smp.truststore.password`**: The password used to access the truststore.
    * **`smp.identifiertype`**: determine the identifier types to be used.
    * **`smp.rest.type`**: this property determines the layout of the REST responses.
