This tutorial will show you how to add evidence to an association published as a Nanopub using the Nanobench.

The evidences uses the [BioLink model](https://biolink.github.io/biolink-model/docs/).

Duration: 10min

## Start the Nanobench 🛋️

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

## Search for the association 🔎

Use the Nanobench Search page:

http://localhost:37373/search

## Add an evidence 📝

Click on **add evidence** at the right of the Nanopub URL

![Add evidence](add-evidence-search-screenshot.png)

---

Add the evidences information in the prefilled Nanopub template:

![Add evidence](add-evidence-template-screenshot.png)