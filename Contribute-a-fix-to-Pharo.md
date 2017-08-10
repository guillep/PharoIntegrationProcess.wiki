- Download and launch latest 7.0 pharo:

```smalltalk
wget -O - get.pharo.org/70+vm | bash
./pharo-ui Pharo.image
```

- Setup Iceberg

To be able to contribute to Pharo, you need a pharo git repository.
A freshly downloaded Pharo image has iceberg installed, and a pharo repository pre-configured.
However, since pharo is a system repository and not everybody would like to edit it, it is hidden by default:

![](figures/pharo_repo_hidden.png)