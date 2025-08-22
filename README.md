# FiresatIIProject

[![Build Status](https://github.com/MarconiEngineering/firesatiiproject/actions/workflows/ci.yml/badge.svg)](https://github.com/MarconiEngineering/firesatiiproject/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/opencaesar/firesatiiproject?label=Release)](https://github.com/MarconiEngineering/firesatiiproject/releases/latest)
[![Documentation](https://img.shields.io/badge/Documentation-HTML-orange)](https://www.MarconiEngineering.com/firesatiiproject/) 

This repository has a firesatiiproject [OML](https://github.com/opencaesar/oml) project. It is meant to be forked as a starting point by pressing the 'Use this firesatiiproject' button above.

> this firesatiiproject is suitable for use with OML Rosetta and OML Luxor (but not OML Vision)

## Clone
```
  git clone https://github.com/MarconiEngineering/firesatiiproject.git
  cd firesatiiproject
```

## Build

Check the consistency of the dataset

```
./gradlew build
```

## Generate Docs

Generate documentation from dataset

```
./gradlew generateDocs
```

## Start Fuseki Server

Start the Fuseki triple store

```
./gradlew startFuseki
```

Navigate to http://localhost:3030

Verify you see a dataset: `firesatiiproject`

## Stop Fuseki Server

Stop the Fuseki triple store

```
./gradlew stopFuseki
```

## Load Dataset to Fuseki

Load the dataset to Fuseki server

```
./gradlew load
```

Navigate to http://localhost:3030/#/dataset/firesatiiproject/info

Click on `count triples in all graphs` and observe the triple counts

## Run SPARQL Queries

Run the SPARQL queries

```
./gradlew query
```

Inspect the results at `build/results/firesatiiproject`

## Run SHACL Rules
Run the SHACL rules

```
./gradlew validate
```

Inspect the results at `build/logs/firesatiiproject`

## Publish to Maven Local

Publish the OML dataset as an archive in the local maven repo

```
./gradlew publishToMavenLocal
```

Inspect the OML archive

```
ls ~/.m2/repository/MarconiEngineering/com/firesatiiproject
```

## Customize firesatiiproject

The name of this project is `firesatiiproject`. You can change it to your own project name. The easiest way to do this is to look for the word `firesatiiproject` in this repo and replace it. The files that need to be changes include:

- `.project` (name)
- `.catalog.xml` (first rewriteURI)
- `README.md` (various places)
- `.oml/fuseki.ttl` (fuseki:name)
- `.oml/oml.yml` (various places)
- `src/oml/*` (namespaces of ontologies)
- `src/sparcl/*` (namespaces of ontologies)
- `src/shacl/*` (namespaces of ontologies)
