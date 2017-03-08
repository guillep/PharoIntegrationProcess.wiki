As Pharo is moving its infrastructure to git, this will impact on the way we propose fixes for Pharo.

## Pharo In Git

Pharo sources will be hosted in a git repository with a set of well known **main** branches. For example:
 - stable
 - development
 - 6.0
 - 5.0

These branches will, if the used infrastructure allows it, be protected for write. Only administrators and an automatic merge tool will be able to commit in them.

Well known users will also have the right of publishing their own branches. These branches are meant to be used as an inbox. For example, when proposing a fix for issue 1923, a branch `issue_1923` will be created and used to store the proposed fix.

> NOTE: The creation of such branches will be automatized by an iceberg plugin

## Submitting a Fix

The way to request an integration in on a **main** branch is by doing a pull request (PR). A PR may be issued by a user from a user-specific branch on the main repository, or from a fork.

> NOTE: Issuing PR will also be automatized by an iceberg plugin

## Validations per PR

A continuous integration job (e.g., in travis) will be run on each PR on a matrix per platform (the combinations of windows, mac, linux, 32 and 64 bits) doing the following tasks:
 - Bootstrap
 - Test Validation
 - Rule Validation
 - Updating the issue tracker with the validation information. For travis, this update may contain a link to the job with its console output and error report.

## Integration of a PR

Integration of an PR will be decided and issued by an integrator, following the automatic validations and developer's reviews. 

> NOTE: In the future we would like to have a voting system to manage automatic integrations

A continuous integration job will be run on each integration on a matrix per platform (the combinations of windows, mac, linux, 32 and 64 bits) doing the following tasks:
 - Send a mail informing about the integration
 - Bootstrap
 - Test Validation
 - Rule Validation
 - Upload the generated images and test results to a file server