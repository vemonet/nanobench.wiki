## Start the Nanobench from source code for development

Clone the repository 📥

```bash
git clone https://github.com/vemonet/nanobench.git
cd nanobench
```

* `main` branch for the Translator project Nanobench
* `master` branch for the original [peta-pico/nanobench ](https://github.com/peta-pico/nanobench)

Start the Nanobench on http://localhost:37373 🛋️

```bash
mvn clean tomcat7:run
```

## Updating the Nanobench for the Translator

When new features are added:
1. Create a new branch from `master` (which is kept synchronized with the original Nanobench)

```bash
git checkout master
git checkout -b add-new-feature
```

2. Once the feature is added: pull request to https://github.com/peta-pico/nanobench/compare
3. Merge your new branch to `master` branch (the clone of the original nanobench master), then the `master` in the `main` branch (which has some changes specific for the Translator project and is used as default branch)

```bash
git checkout master
git merge add-new-feature
git checkout main
git merge master
```

4. Build the Nanobench from the `main` branch for the Translator project

```bash
mvn clean tomcat7:run
```

## Build the nanobench.jar

Go to the `package/` folder and run:

```bash
./package.sh 
```

It will generate a `nanobench.jar` file and some `.zip` files.

> You can upload the `nanobench.jar` file as a release on GitHub

## Where to go

### Add button to template embedded in Nanopubs

The button `add evidence` embedded on each nanopublication can be updated in this file: `src/main/java/org/petapico/nanobench/NanopubItem.java` in the `main` branch (change only related to the Translator)

### Change the API resolution in templates

To change how Nanobench resolves API in Nanopublications templates: go in `template.java`, check the method `getPossibleValuesFromApi` (OLS API, Translator NameResolution API, etc)