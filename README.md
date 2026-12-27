# Blaser lab templates

Analysis and R package starting files for rcommons 0.1.0.9034 or later.
The template repository is independent of the projects it generates.
No companion R package is required.

## Try a local checkout

```r
repo <- "~/workspace/lab-templates"
options(rcommons.author = person("Alex","Example", email = "alex@example.org",
                                role = c("aut","cre")))
rcommons::init("~/workspace/new_study", template = repo)
rcommons::init("~/workspace/study.data", kind = "package", template = repo,
  template_args = list(title = "Study Data", news = TRUE,
    fields = list(Version = "0.1.0", Description = "Contains the study data.")))
```

Use a new destination. A local directory reads current edits. Append
`@v1.0.0` to use that committed tag. After publishing on GitHub you can
also use `owner/repository@v1.0.0`. For shared deployments the administrator
refreshes the approved snapshot with `rcommons::template_update()`.
Existing projects retain their files. Review .rcommons for the source and
revision used at creation.

## Work with Git

Open `R/git_commands.R` in an analysis project or
`inst/data-raw/git_commands.R` in a package. Both scripts are tracked with the project.
Run individual commands in RStudio. Sourcing the whole file does nothing.
Use rcommons 0.1.0.9034 or later and Git 2.23 or later on your PATH.

For existing projects, save any personal edits elsewhere before replacing
your local script with the matching template. Remove the corresponding
`git_commands.R` exclusion from `.gitignore`, review the script for private
details and commit it with the ignore change. Keep local configuration and
regenerated copies ignored. The package script stays out of source builds
through `.Rbuildignore`.

For an empty repository, commit on `main` first. If the remote is empty,
run `rcommons::git_push_all()` before creating a working branch.
For routine changes, `rcommons::git_easy_branch()` uses your login followed
by `_working`. Review the staged diff in RStudio's Git pane and run
`rcommons::git_commit()` to enter a message in the console. On a clean working branch,
`rcommons::git_finish()` updates the main branch, pushes to all configured
remotes and removes the local working branch after verification.
See [Working together with Git](https://github.com/blaserlab/rcommons/blob/main/vignettes/git-workflow.Rmd)
for fork setup, restoring files and recovering from an interrupted push.

## Customize

1. Edit ordinary UTF-8 files ending in .tmpl. The suffix is removed at
   creation. Common files are rendered first. A project or package file
   with the same output path takes precedence. For example the package
   Git exclusions allow `data/*.rda` and ignore `inst/extdata/`. Files in
   `inst/extdata/` can still be included in a local R package build.
2. Use dot-gitignore.tmpl for .gitignore and _dir.tmpl for an empty
   directory. Empty directories may disappear when cloning a new project.
   Use simple filenames. Do not include symlinks, Git submodules, startup
   files or managed rcommons state.
3. Built-in tokens are {{name}}, {{title}}, {{author}}, {{authors}},
   {{holder}}, {{year}} and {{version}}. The plural authors token holds
   the R expression for DESCRIPTION. To add {{lab}}, pass
   `template_args = list(vars = list(lab = "Blaser lab"))`.
   Values are literal text. Keep user text out of executable code.
4. Edit dependencies.R.tmpl and configs.R.tmpl together. Add an
   example script under project/R/figs as example.R.tmpl. Keep code for
   package data preparation in package/inst/data-raw.
5. Test both kinds with a local checkout. Review generated files, build
   a test package, then commit your edits and tag a release. Group
   snapshots use committed files only. Shared template changes take
   effect for new projects after the administrator refreshes the cache.

Use the template vignette in rcommons for deployment and recovery.
The initial files adapt the MIT-licensed blaseRtemplates project. See NOTICE.
