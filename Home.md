Welcome to the Nanobench 🛋️ wiki

In this wiki you can find:
* How to [add an evidence to an association published as a Nanopub](Add-an-evidence-to-an-association)
* [Development guidelines](Development-guidelines) for the Translator Project 

Download the latest release of the `nanobench.jar`:

```bash
curl -s https://api.github.com/repos/peta-pico/nanobench/releases/latest \
    | grep "nanobench-*.zip" \
    | cut -d : -f 2,3 \
    | tr -d \" \
    | wget -O /opt/nanobench-*.zip -qi -
```