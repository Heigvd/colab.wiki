# Current versions

## Java
### version
temurin 11

see 
* [ci.yml > java-version](https://github.com/Heigvd/colab/blob/main/.github/workflows/ci.yml)
* [gh-pages.yml > java-version](https://github.com/Heigvd/colab/blob/main/.github/workflows/gh-pages.yml)
* [pom.xml > java.version / maven.compiler.source + maven.compiler.target](https://github.com/Heigvd/colab/blob/main/pom.xml)
* [JavaDocExtractor.java > SupportedSourceVersion](https://github.com/Heigvd/colab/blob/main/client-generator-model/src/main/java/ch/colabproject/colab/generator/model/tools/JavaDocExtractor.java)
* [Dockerfile > FROM eclipse-temurin](https://github.com/Heigvd/colab/blob/main/colab-webapp/src/main/docker/colab/Dockerfile)

### end of life
at least 31.10.2027

## Typescript
### version
4.9.5

## React
### version
18.2.0

### end of life
active support : 05.12.2024

security support : alive

## Node
### version
20

see [ci.yml > node-version](https://github.com/Heigvd/colab/blob/main/.github/workflows/ci.yml)

### end of life
active support : 22.10.2024

security support : 30.04.2026

# Upgrade
## Java
### direct dependencies
* Jakarta (see [compatibility matrix](https://en.wikipedia.org/wiki/Jakarta_EE))