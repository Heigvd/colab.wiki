# Tests
## Quick test that the structure is ok
Run `mvn clean install -DskipTests`

`mvn test -pl colab-tests -Dtest=CypressTest`

`mvn test -pl colab-tests -Dtest=InstanceMakerRestEndpointTest`

`./run` in colab-webapp

## Deep test that everything is ok
`mvn -Dpmd.failurePriority=5 -B clean install`

`mvn -Dreporting -DskipTests -B clean package`

`mvn -Dreporting -B site site:stage`