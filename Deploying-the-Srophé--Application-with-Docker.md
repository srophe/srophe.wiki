##References 
Offical eXist-db Docker documentation:  [https://github.com/eXist-db/exist/blob/35ef4f35ffd13ab5890857739be40a1351b3a686/exist-docker/src/main/resources-filtered/README.md]
https://github.com/eXist-db/exist/blob/35ef4f35ffd13ab5890857739be40a1351b3a686/exist-docker/src/main/resources-filtered/README.md

##Requirements
??

###Sample installation: 
https://github.com/srophe/srophe-docker

###Setup
srophe-docker/
- autodeploy/
--- srophe.xar (srophe eXist application)
--- srophe-data.xar (application TEI data)
--- expath-crypto-exist-lib-0.6.xar (used for GitHub webhook syncing)
--- functx-1.0.xar	(used by Srophe application)
--- githubxq-1.0.5.xar (used for GitHub webhook syncing)
- conf/ (Optional. For making custom changes to the default eXist-db setup)
--- controller-config.xml	(Include only IF you want to change application root)
--- exist-webapp-context.xml (Include only IF you want to change application root)
--- conf.xml (Changes may include changing you cache settings [see: https://exist-db.org/exist/apps/doc/tuning] <db-connection cacheSize="256M" checkMaxCacheSize="true" collectionCache="64M" database="native" files="webapp/WEB-INF/data" pageSize="4096" nodesBuffer="1000" cacheShrinkThreshold="10000" doc-ids="default" minDiskSpace="128M"> )
- Dockerfile
- docker-compose?

## Example Docker file, simple single stage:
Simple single stage setup: 
```
# Specify the eXist-db release as a base image
FROM existdb/existdb:5.0.0

# Copy Srophe required libraries/modules to autodeploy, include the srophe.xar and the srophe-data.xar
COPY autodeploy/*.xar /exist/autodeploy/

# OPTIONAL: Copy custom controller-config.xml to WEB-INF. This sets the root app to srophe.
COPY conf/controller-config.xml /exist/webapp/WEB-INF/

# OPTIONAL: Copy custom jetty config to set context to '/'
# See: https://exist-open.markmail.org/message/gjp2po2ducmckvix?q=set+app+as+root+order:date-backward
COPY conf/exist-webapp-context.xml /exist/tools/jetty/webapps/

EXPOSE 8080 8443

# Start eXist-db
CMD [ "java", "-jar", "start.jar", "jetty" ]
```