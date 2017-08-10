## Setting up the development environment

### Download and launch latest 7.0 pharo:

```smalltalk
wget -O - get.pharo.org/70+vm | bash
./pharo-ui Pharo.image
```

### Setup Iceberg

To be able to contribute to Pharo, you need a pharo git repository.
A freshly downloaded Pharo image has iceberg installed, and a pharo repository pre-configured.
However, since pharo is a system repository and not everybody would like to edit it, it is hidden by default:

![](figures/pharo_repo_hidden.png)

Click on the little button on the top right to access iceberg settings and configure as visible the system repositories.

![](figures/iceberg_settings_button.png)

And activate the option:

![](figures/iceberg_system_repositories_settings_.png)

> Current iceberg version does not refresh automatically. Close Iceberg and re-open it to see the changes take place.

> _Tip:_ if you want to always see it, even for new images, click on **Store Settings**!

Now you should see the hidden system repository as follows:

![](figures/iceberg_repo_unbound.png)

The red line indicates there is a repository that misses a local repository. If you click on the repository, you'll be given three options:

![](figures/iceberg_repo_unbound_options.png)

 - **Edit...**: to use when you already have a pharo clone
 - **Clone**: if you want iceberg to automatically clone a repository for you
 - **Forget**: to remove the repository from the image

#### Option 1: if you want to clone a fresh pharo repository

> This is broken so far...

#### Option 2: if you already have a pharo clone

Click on the **Clone** button and the following dialog will appear:

![](figures/iceberg_select_clone_location.png)

Browse your disk and select the following:
 - Local directory: the directory of your clone
 - Code subdirectory: put the string _src_, since pharo code is in a src subdirectory

Once that is done, you'll see that iceberg refreshes and shows you the correct data:

![](figures/iceberg_pharo_configured.png)