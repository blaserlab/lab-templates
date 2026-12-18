# Blaser lab templates

Analysis and R package starting files for rcommons 0.1.0.9019 or later.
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

## Customize

1. Edit ordinary UTF-8 files ending in .tmpl. The suffix is removed at
   creation. Common files are rendered first. A project or package file
   with the same output path takes precedence. For example the package
   Git exclusions explicitly track data/*.rda.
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
