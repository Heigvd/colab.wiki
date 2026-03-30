### Changes in the data model

see [the wiki page of Wegas](https://github.com/Heigvd/Wegas/wiki/Liquibase).

The two databases are : 
1. colab_test to run automated tests
1. colab for live usage

The changelogs are stored in `src/main/resources/META-INF/dbchangelogs`.

```sh
#!/bin/bash

LIQUIBASE_FOLDER=<PATH TO THE LIQUIBASE FOLDER YOU JUST DOWNLOADED>

## The 'production' database
FROM_PG_HOST=localhost
FROM_PG_PORT=5432
FROM_DB_NAME=colab
FROM_USER=colab
FROM_PASSWORD=<PASSWORD>

## The 'test' database
TO_PG_HOST=localhost
TO_PG_PORT=5432
TO_DB_NAME=colab_test
TO_USER=colab_test
TO_PASSWORD=<PASSWORD>

FILENAME=`date +"%s"`.xml
 
${LIQUIBASE_FOLDER}/liquibase \
    --changeLogFile=${FILENAME} \
    --url="jdbc:postgresql://${FROM_PG_HOST}:${FROM_PG_PORT}/${FROM_DB_NAME}" \
    --username=${FROM_USER} \
    --password=${FROM_PASSWORD} \
    diffChangeLog \
    --referenceUrl="jdbc:postgresql://${TO_PG_HOST}:${TO_PG_PORT}/${TO_DB_NAME}" \
    --referencePassword=${TO_PASSWORD} \
    --referenceUsername=${TO_USER}

DIFF_RC = $rc

if [[ "$?" -ne 0 ]] ; then
  echo 'could not generate diff';
  exit $DIFF_RC;
else
  echo
  echo 'Sucessfull!'
  echo
  echo "Please review the changeLog (${FILENAME}) then"; 
  echo '  1. move it to the changelogs directory: '
  echo "       mv ${FILENAME} colab-api/src/main/resources/META-INF/dbchangelogs/"
  echo '  2. rebuild the war'
  echo '       mvn -pl colab-api,colab-webapp -DskipTests=true -DskipWebappYarn=true install'
  echo '  3. hot-deploy the app'
  echo '       touch colab-webapp/target/coLAB/.reload'
  echo 
  exit $DIFF_RC;
fi
```

#### Summary 
1. Do changes in the datamodel
1. Build colab-api (`mvn -pl colab-api install -DskipTests`)
1. Run any test (eg. `mvn test -pl colab-tests -Dtest=ProjectRestEndpointTest#testUpdateProject`)
1. Execute the liquibase diff script (`run-liquibase-diff.sh`)
1. Review the changeLog 
1. Move it to the changelogs directory (`colab-api/src/main/resources/META-INF/dbchangelogs/`)
1. Build the app (`mvn install -DskipTests -DskipWebappYarn`)
1. Deploy colab (`./run` in colab-webapp)


#### Resources
* Download liquibase CLI https://github.com/liquibase/liquibase/releases
* Liquibase Changes documentation https://docs.liquibase.com/change-types/home.html