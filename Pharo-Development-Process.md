# The Pharo Repository

So far, Pharo releases a new version once a year, around the month of may.

In 2017, the development process of Pharo moved to a [git based repository](https://github.com/pharo-project/pharo). Contributions are expected in the form of pull requests.

The Pharo repository is organized in two main branches:
 - **master**: branch of the latest stable pharo release. So far this points to latest pharo 6.0 and it will be updated with next Pharo 7 release. It does not manage 6.1 or other intermediate versions so far because previous versions were not managed through git.
 - **development**: branch of the current development

By default, pharo development takes place in the **development** branch. This means that [latest images](http://files.pharo.org/image/70/) are generated from the development branch, and people contributing should start from it.
This means in practice:

 - bug fixes should be worked on branches started from **development**
 - pull requests should be issued to the **development** branch

# Validation Process

Once a pull request is issued, the [inria jenkins server](ci.inria.fr/pharo-ci-jenkins2/) will launch the [validation process](https://ci.inria.fr/pharo-ci-jenkins2/job/Test%20pending%20pull%20request%20and%20branch%20Pipeline/view/change-requests/). The validation process proceeds then to execute the job described in the `Jenkinsfile` file in the pharo repository.

Having a jenkins file to describe the build process is good because it forces us to version the build process along with the built code. This jenkins file is written in a groovy dsl named [scripted pipeline](https://jenkins.io/doc/pipeline/). So far the process makes the following steps:

 1. Checks out the code
 2. Bootstraps the image (generate an image from sources)
 3. Runs several initializations on the bootstrapped image, generating several intermediate images
   - *compiler* image containing just the compiler
   - *core* image containing compiler and packages
   - *monticello bootstrap* image containing core + monticello for local repositories
   - *monticello* image containing monticello bootstrap and remote repositories
   - *metacello* image containining monticello with metacello
   - full image loads `BaselineOfIDE` into a metacello image to generate the final image
 4. All 32 bit images are transformed into 64 bits format. We are not generating 64 bits images form scratch because the loading of `BaselineOfIDE` makes the VM crash.
 5. Run tests on all platforms 

# Integration

Integration happens when somebody with admin rights in the pharo repository accepts a pull request for merge. This can be done from two different places:

- From the github UI

Github proposes the following button at the bottom of a pull request page.

![](figures/merge_github.png)

From there you can merge, rebase, or even squash the change.

- From iceberg

Pharo integrators can also use the github plugin from iceberg to review and accept pull requests:

![](figures/iceberg_github_plugin.png)

If you select **Review pull requests...**, iceberg will show you the pull requests of your *origin* repository.
If you want to take a look at the pull requests in a given remote, go to the remotes tab and access the github plugin from there.

![](figures/iceberg_show_pull_requests.png)

That view will show you for each open pull request:
 - the url
 - its author
 - if it can cleanly merge
 - its status (if validations passed)
 
If you want to review a given pull request, in the contextual menu you have the option **Review pull request...**. This will take you to the following view:

![](figures/iceberg_merge_pull_request.png)

That view will show you the commits in the pull request (in bold) and its ancestors. On the right, you'll see the diff of that commit against its previous commit, against its destination (usually the development branch) and against the image. Below, you'll see other metadata such as the author, data and time, commit id and pull request comment.

You'll be given three options:
 - **Merge into image**: merge the changes into your image so you can test locally.
 - **Accept pull request**: opens a dialog to merge and close the pull request.
 - **Reject pull request**: closes the pull request without merging it.

So far, the plugin does not communicate to FogBugz. This means you will need to close the corresponding issue by hand.

# Continuous Delivery

After every integration, the validation process will run again against the development branch. When run against the development branch, an extra step uploading the generated images to the file server before running the tests. Build artifacts are uploaded to:

> http://files.pharo.org/image/70/

And are named following this name convention:

> Pharo[KIND]-7.0.0-alpha.build.[BUILD_NUMBER].sha.[HASH].arch.[ARCHITECTURE]bit.zip

Where:

- **KIND**: is the kind of image as explained before:
   - *compiler* image containing just the compiler
   - *core* image containing compiler and packages
   - *monticello bootstrap* image containing core + monticello for local repositories
   - *monticello* image containing monticello bootstrap and remote repositories
   - *metacello* image containining monticello with metacello
   - an empty kind means full image
- **BUILD_NUMBER**: is the number of the jenkins build that generated the artifact
- **HASH**: is the hash of the commit built
- **ARCHITECTURE**: 32 or 64 bits

Moreover, other artifacts are uploaded for simplicity:
 - **latest.zip**: is the latest 32 bits pharo image
 - **latest-32.zip**: same as latest.zip
 - **latest-64.zip**: is the latest 64 bits pharo image
 - **latest-minimal.zip**: is the latest 32 bits metacello pharo image
 - **latest-minimal-32.zip**: same as latest-minimal.zip
 - **latest-minimal-64.zip**: is the latest 64 bits metacello pharo image
 
These update also automatically the zeroconf scripts.