## Updating templates for integrated button

The button `add evidence` can be easily updated in this file: `src/main/java/org/petapico/nanobench/NanopubItem.java` in the `main` branch

When new features are added:
1. Create a new branch from `master` (which is kept synchronized with the original Nanobench)
2. Once the feature is added: pull request to https://github.com/peta-pico/nanobench
3. Merge the `master` branch (clone of the original nanobench master) to the `main` branch (which has some changes specific for the Translator project)
4. Build the Nanobench from the `main` branch

```bash
mvn clean tomcat7:run
```