renv is installed in the Science-on-Stage repository. The purpose of renv is to avoid package conflicts in the future.

## renv workflow

The general workflow when working with renv is:

* Call renv::init() to initialize a new project-local environment with a private R library
* The general workflow when working with renv is:
* Call renv::init() to initialize a new project-local environment with a private R library,
* Work in the project as normal, installing and removing new R packages as they are needed in the project,
* Call renv::snapshot() to save the state of the project library to the lockfile (called renv.lock),
* Continue working on your project, installing and updating R packages as needed.
* Call renv::snapshot() again to save the state of your project library if your attempts to update R packages were successful, or call renv::restore() to revert to the previous state as encoded in the lockfile if your attempts to update packages introduced some new problems.Work in the project as normal, installing and removing new R packages as they are needed in the project,

https://rstudio.github.io/renv/articles/renv.html

## Collaboration

1. If you’re planning to collaborate with others using renv, we recommend the following steps to get started:

2. Select a way to share your project sources. We recommend using a version control system alongside a public repository; e.g. git with GitHub, but many other options are available.

3. One user (perhaps yourself) should explicitly initialize renv in the project, via renv::init(). This will create the initial renv lockfile, and also write the renv auto-loaders to the project’s .Rprofile and renv/activate.R. These will ensure the right version of renv is downloaded and installed for your collaborators when they start in this project.

4. Share your project sources, alongside the generated lockfile renv.lock. Be sure to also share the generated auto-loaders in .Rprofile and renv/activate.R.

1. When a collaborator first launches in this project, renv should automatically bootstrap itself, thereby downloading and installing the appropriate version of renv into the project library. After this has completed, they can then use renv::restore() to restore the project library locally on their machine.

For more information on collaboration strategies, please visit environments.rstudio.com.

https://rstudio.github.io/renv/articles/collaborating.html