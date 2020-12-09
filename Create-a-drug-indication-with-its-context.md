This tutorial will show you how to **use the [Nanobench](https://github.com/vemonet/nanobench)** to publish a drug indication with its context as a Nanopublication

The drug indication nanopublication uses the [BioLink model](https://biolink.github.io/biolink-model/docs/) (in the RDF standard).

> Duration: 10min 🕐

# Start the Nanobench 🛋️

You need to have Java installed (version 1.7 or higher), which you can [download here](https://www.java.com/download/).

### From the source code

You will need to have [maven installed](https://maven.apache.org/install.html) to start the application from the source code.

1. Clone the repository

```bash
git clone https://github.com/vemonet/nanobench.git
cd nanobench
```

2. Start the Nanobench at http://localhost:37373 

```bash
mvn clean tomcat7:run
```

> N.B.: a precompiled jar will be provided later.

# Create a drug indication 💊

1. Go to http://localhost:37373/publish

2. Click on the template **[Defining a biomedical association with its context using the BioLink model](http://localhost:37373/publish)**.

3. Fill the association informations in the template, using autocomplete for a few entities and relations:

   * Define the `subject` and `object` of the association using the [Translator Name Resolver API](http://robokop.renci.org:2434/docs).
   * Define the type of relation using the Relation Ontology from the Ontology Lookup Service API
   * Define the category of the relation with the [BioLink model through BioPortal search API](https://bioportal.bioontology.org/ontologies/BLM) (N.B.: only classes available, properties no properly parsed by BioPortal).

![Create an drug indication](add-drug-indication-template-screenshot.png)


# Search for the association 🔎

Use the [Nanobench Search page](http://localhost:37373/search) at http://localhost:37373/search to search for published Nanopublications
