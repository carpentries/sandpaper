# Get the configuration parameters for the lesson

Get the configuration parameters for the lesson

## Usage

``` r
get_config(path = ".")
```

## Arguments

- path:

  path to the lesson

## Value

a yaml list

## Examples

``` r
tmp <- tempfile()
create_lesson(tmp, open = FALSE, rmd = FALSE)
#> → Creating Lesson in /tmp/Rtmp45UcuB/file1ce0249d253c...
#> ℹ No schedule set, using Rmd files in episodes/ directory.
#> → Creating Lesson in /tmp/Rtmp45UcuB/file1ce0249d253c...

#> → To remove this message, define your schedule in config.yaml or use `set_episodes()` to generate it.
#> → Creating Lesson in /tmp/Rtmp45UcuB/file1ce0249d253c...

#> ────────────────────────────────────────────────────────────────────────
#> → Creating Lesson in /tmp/Rtmp45UcuB/file1ce0249d253c...

#> ℹ To save this configuration, use
#> 
#> set_episodes(path = path, order = ep, write = TRUE)
#> → Creating Lesson in /tmp/Rtmp45UcuB/file1ce0249d253c...

#> ☐ Edit /tmp/Rtmp45UcuB/file1ce0249d253c/episodes/introduction.md.
#> → Creating Lesson in /tmp/Rtmp45UcuB/file1ce0249d253c...

#> ✔ First episode created in /tmp/Rtmp45UcuB/file1ce0249d253c/episodes/introduction.md
#> → Creating Lesson in /tmp/Rtmp45UcuB/file1ce0249d253c...

#> ℹ Using GitHub token for authenticated API request.
#> → Creating Lesson in /tmp/Rtmp45UcuB/file1ce0249d253c...

#> ℹ Downloading workflows from https://api.github.com/repos/carpentries/workbench-workflows/releases/latest
#> → Creating Lesson in /tmp/Rtmp45UcuB/file1ce0249d253c...

#> ℹ Workflows up-to-date!
#> → Creating Lesson in /tmp/Rtmp45UcuB/file1ce0249d253c...

#> ✔ Lesson successfully created in /tmp/Rtmp45UcuB/file1ce0249d253c
#> → Creating Lesson in /tmp/Rtmp45UcuB/file1ce0249d253c...

#> /tmp/Rtmp45UcuB/file1ce0249d253c
get_config(tmp)
#> $carpentry
#> [1] "incubator"
#> 
#> $title
#> [1] "Lesson Title"
#> 
#> $created
#> [1] "2026-12-08"
#> 
#> $keywords
#> [1] "software, data, lesson, The Carpentries"
#> 
#> $life_cycle
#> [1] "pre-alpha"
#> 
#> $license
#> [1] "CC-BY 4.0"
#> 
#> $source
#> [1] "https://github.com/carpentries/file1ce0249d253c"
#> 
#> $branch
#> [1] "main"
#> 
#> $contact
#> [1] "team@carpentries.org"
#> 
#> $episodes
#> [1] "introduction.md"
#> 
#> $learners
#> NULL
#> 
#> $instructors
#> NULL
#> 
#> $profiles
#> NULL
#> 
```
