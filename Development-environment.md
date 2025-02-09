# Development Environment

This document provides an overview of the development environment, including session details, package versions, and deployment options.

---

## 1. Session Information

The current development environment, including R version, platform, and locale settings, is displayed using `sessionInfo()`.

```r
> sessionInfo()

R version 4.2.1 (2022-06-23 ucrt)
Platform: x86_64-w64-mingw32/x64 (64-bit)
Running under: Windows 10 x64 (build 19045)

Matrix products: default

locale:
[1] LC_COLLATE=English_United States.utf8 
[2] LC_CTYPE=English_United States.utf8   
[3] LC_MONETARY=English_United States.utf8
[4] LC_NUMERIC=C                          
[5] LC_TIME=English_United States.utf8    

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] DT_0.28       shinyjs_2.1.0 shiny_1.7.3  

loaded via a namespace (and not attached):
 [1] Rcpp_1.0.9        digest_0.6.29     later_1.3.0       mime_0.12        
 [5] R6_2.5.1          lifecycle_1.0.4   xtable_1.8-4      magrittr_2.0.3   
 [9] rlang_1.1.1       cli_3.4.1         promises_1.2.0.1  ellipsis_0.3.2   
[13] htmlwidgets_1.5.4 httpuv_1.6.6      fastmap_1.2.0     compiler_4.2.1   
[17] htmltools_0.5.8.1
```

## 2. Installed and Loaded Packages (Dependencies)

The following R code retrieves information about all loaded namespaces (dependencies), listing their version details.

```r
do.call(
    what = "cat",
    args = lapply(
        loadedNamespaces(),
        function(i){
            c(
                paste(
                    i,
                    ": ",
                    packageDescription(i),
                    "\n",
                    sep = ""
                ),
                "\n\n"
            )
        }
    )
)

Rcpp: Rcpp
 Rcpp: Seamless R and C++ Integration
 Rcpp: 1.0.9
 Rcpp: 2022-07-02
 Rcpp: Dirk Eddelbuettel, Romain Francois, JJ Allaire, Kevin Ushey, Qiang Kou,
 Nathan Russell, Inaki Ucar, Douglas Bates and John Chambers
 Rcpp: Dirk Eddelbuettel <edd@debian.org>
 Rcpp: The 'Rcpp' package provides R functions as well as C++ classes which
 offer a seamless integration of R and C++. Many R data types and objects can be
 mapped back and forth to C++ equivalents which facilitates both writing of new
 code as well as easier integration of third-party libraries. Documentation
 about 'Rcpp' is provided by several vignettes included in this package, via the
 'Rcpp Gallery' site at <https://gallery.rcpp.org>, the paper by Eddelbuettel and
 Francois (2011, <doi:10.18637/jss.v040.i08>), the book by Eddelbuettel (2013,
 <doi:10.1007/978-1-4614-6868-4>) and the paper by Eddelbuettel and Balamuta (2018,
 <doi:10.1080/00031305.2017.1375990>); see 'citation("Rcpp")' for details.
 Rcpp: methods, utils
 Rcpp: tinytest, inline, rbenchmark, pkgKitten (>= 0.1.2)
 Rcpp: https://www.rcpp.org,
https://dirk.eddelbuettel.com/code/rcpp.html,
https://github.com/RcppCore/Rcpp
 Rcpp: GPL (>= 2)
 Rcpp: https://github.com/RcppCore/Rcpp/issues
 Rcpp: rcpp-devel@lists.r-forge.r-project.org
 Rcpp: 6.1.1
 Rcpp: yes
 Rcpp: 2022-07-02 15:34:02 UTC; edd
 Rcpp: CRAN
 Rcpp: 2022-07-08 23:10:06 UTC
 Rcpp: R 4.2.1; x86_64-w64-mingw32; 2022-10-09 00:50:21 UTC; windows
 Rcpp: ucrt
 Rcpp: x64
 

 grDevices: grDevices
 grDevices: 4.2.1
 grDevices: base
 grDevices: The R Graphics Devices and Support for Colours and Fonts
 grDevices: R Core Team and contributors worldwide
 grDevices: R Core Team <do-use-Contact-address@r-project.org>
 grDevices: R-help mailing list <r-help@r-project.org>
 grDevices: Graphics devices and support for base and grid graphics.
 grDevices: Part of R 4.2.1
 grDevices: KernSmooth
 grDevices: yes
 grDevices: R 4.2.1; x86_64-w64-mingw32; 2022-06-23 09:29:42 UTC; windows
 grDevices: ucrt
 

 digest: digest
 digest: Dirk Eddelbuettel <edd@debian.org> with contributions 
 by Antoine Lucas, Jarek Tuszynski, Henrik Bengtsson, Simon Urbanek,
 Mario Frasca, Bryan Lewis, Murray Stokely, Hannes Muehleisen,
 Duncan Murdoch, Jim Hester, Wush Wu, Qiang Kou, Thierry Onkelinx, 
 Michel Lang, Viliam Simko, Kurt Hornik, Radford Neal, Kendon Bell,
 Matthew de Queljoe, Ion Suruceanu, Bill Denney, Dirk Schumacher,
 and Winston Chang.
 digest: 0.6.29
 digest: 2021-11-30
 digest: Dirk Eddelbuettel <edd@debian.org>
 digest: Create Compact Hash Digests of R Objects
 digest: Implementation of a function 'digest()' for the creation of hash
 digests of arbitrary R objects (using the 'md5', 'sha-1', 'sha-256', 'crc32',
 'xxhash', 'murmurhash', 'spookyhash' and 'blake3' algorithms) permitting easy
 comparison of R language objects, as well as functions such as'hmac()' to
 create hash-based message authentication code. Please note that this package
 is not meant to be deployed for cryptographic purposes for which more
 comprehensive (and widely tested) libraries such as 'OpenSSL' should be
 used.
 digest: https://github.com/eddelbuettel/digest,
http://dirk.eddelbuettel.com/code/digest.html
 digest: https://github.com/eddelbuettel/digest/issues
 digest: R (>= 3.3.0)
 digest: utils
 digest: GPL (>= 2)
 digest: tinytest, simplermarkdown
 digest: simplermarkdown
 digest: yes
 digest: 2021-11-30 23:41:39 UTC; edd
 digest: CRAN
 digest: 2021-12-01 07:40:02 UTC
 digest: R 4.2.1; x86_64-w64-mingw32; 2022-10-09 00:43:17 UTC; windows
 digest: ucrt
 digest: x64
 

 later: later
 later: Package
 later: Utilities for Scheduling Functions to Execute Later with Event
Loops
 later: 1.3.0
 later: c(
    person("Winston", "Chang", role = c("aut", "cre"), email = "winston@rstudio.com"),
    person("Joe", "Cheng", role = c("aut"), email = "joe@rstudio.com"),
    person(family = "RStudio", role = "cph"),
    person("Marcus", "Geelnard", role = c("ctb", "cph"), comment = "TinyCThread library, https://tinycthread.github.io/"),
    person("Evan", "Nemerson", role = c("ctb", "cph"), comment = "TinyCThread library, https://tinycthread.github.io/")
    )
 later: Executes arbitrary R or C functions some time after the current
    time, after the R execution stack has emptied. The functions are scheduled
    in an event loop.
 later: https://github.com/r-lib/later
 later: https://github.com/r-lib/later/issues
 later: MIT + file LICENSE
 later: Rcpp (>= 0.12.9), rlang
 later: Rcpp
 later: 7.1.1
 later: C++11
 later: knitr, rmarkdown, testthat (>= 2.1.0)
 later: knitr
 later: UTF-8
 later: yes
 later: 2021-08-18 14:03:28 UTC; barret
 later: Winston Chang [aut, cre],
  Joe Cheng [aut],
  RStudio [cph],
  Marcus Geelnard [ctb, cph] (TinyCThread library,
    https://tinycthread.github.io/),
  Evan Nemerson [ctb, cph] (TinyCThread library,
    https://tinycthread.github.io/)
 later: Winston Chang <winston@rstudio.com>
 later: CRAN
 later: 2021-08-18 16:30:06 UTC
 later: R 4.2.2; x86_64-w64-mingw32; 2022-11-03 02:31:48 UTC; windows
 later: ucrt
 later: x64
 

 mime: mime
 mime: Package
 mime: Map Filenames to MIME Types
 mime: 0.12
 mime: c(
    person("Yihui", "Xie", role = c("aut", "cre"), email = "xie@yihui.name", comment = c(ORCID = "0000-0003-0645-5666")),
    person("Jeffrey", "Horner", role = "ctb"),
    person("Beilei", "Bian", role = "ctb")
    )
 mime: Guesses the MIME type from a filename extension using the data
    derived from /etc/mime.types in UNIX-type systems.
 mime: tools
 mime: GPL
 mime: https://github.com/yihui/mime
 mime: https://github.com/yihui/mime/issues
 mime: 7.1.1
 mime: UTF-8
 mime: yes
 mime: 2021-09-28 02:06:04 UTC; yihui
 mime: Yihui Xie [aut, cre] (<https://orcid.org/0000-0003-0645-5666>),
  Jeffrey Horner [ctb],
  Beilei Bian [ctb]
 mime: Yihui Xie <xie@yihui.name>
 mime: CRAN
 mime: 2021-09-28 05:00:05 UTC
 mime: R 4.2.0; x86_64-w64-mingw32; 2022-04-24 01:19:40 UTC; windows
 mime: ucrt
 mime: x64
 

 R6: R6
 R6: Encapsulated Classes with Reference Semantics
 R6: 2.5.1
 R6: person("Winston", "Chang", role = c("aut", "cre"), email = "winston@stdout.org")
 R6: Creates classes with reference semantics, similar to R's built-in
    reference classes. Compared to reference classes, R6 classes are simpler
    and lighter-weight, and they are not built on S4 classes so they do not
    require the methods package. These classes allow public and private
    members, and they support inheritance, even when the classes are defined in
    different packages.
 R6: R (>= 3.0)
 R6: testthat, pryr
 R6: MIT + file LICENSE
 R6: https://r6.r-lib.org, https://github.com/r-lib/R6/
 R6: https://github.com/r-lib/R6/issues
 R6: 7.1.1
 R6: no
 R6: 2021-08-06 20:18:46 UTC; winston
 R6: Winston Chang [aut, cre]
 R6: Winston Chang <winston@stdout.org>
 R6: CRAN
 R6: 2021-08-19 14:00:05 UTC
 R6: R 4.2.1; ; 2022-10-09 00:43:09 UTC; windows
 

 lifecycle: lifecycle
 lifecycle: Manage the Life Cycle of your Package Functions
 lifecycle: 1.0.4
 lifecycle: c(
    person("Lionel", "Henry", , "lionel@posit.co", role = c("aut", "cre")),
    person("Hadley", "Wickham", , "hadley@posit.co", role = "aut",
           comment = c(ORCID = "0000-0003-4757-117X")),
    person("Posit Software, PBC", role = c("cph", "fnd"))
  )
 lifecycle: Manage the life cycle of your exported functions with shared
    conventions, documentation badges, and user-friendly deprecation
    warnings.
 lifecycle: MIT + file LICENSE
 lifecycle: https://lifecycle.r-lib.org/, https://github.com/r-lib/lifecycle
 lifecycle: https://github.com/r-lib/lifecycle/issues
 lifecycle: R (>= 3.6)
 lifecycle: cli (>= 3.4.0), glue, rlang (>= 1.1.0)
 lifecycle: covr, crayon, knitr, lintr, rmarkdown, testthat (>= 3.0.1),
tibble, tidyverse, tools, vctrs, withr
 lifecycle: knitr
 lifecycle: tidyverse/tidytemplate, usethis
 lifecycle: 3
 lifecycle: UTF-8
 lifecycle: 7.2.1
 lifecycle: no
 lifecycle: 2023-11-06 16:07:36 UTC; lionel
 lifecycle: Lionel Henry [aut, cre],
  Hadley Wickham [aut] (<https://orcid.org/0000-0003-4757-117X>),
  Posit Software, PBC [cph, fnd]
 lifecycle: Lionel Henry <lionel@posit.co>
 lifecycle: CRAN
 lifecycle: 2023-11-07 10:10:10 UTC
 lifecycle: R 4.2.3; ; 2024-04-24 00:58:14 UTC; windows
 

 xtable: xtable
 xtable: 1.8-4
 xtable: 2019-04-08
 xtable: Export Tables to LaTeX or HTML
 xtable: c(person("David B.", "Dahl", role="aut"),
             person("David", "Scott", role=c("aut","cre"),
               email="d.scott@auckland.ac.nz"),
             person("Charles", "Roosen", role="aut"),
             person("Arni", "Magnusson", role="aut"),
             person("Jonathan", "Swinton", role="aut"),
             person("Ajay", "Shah", role="ctb"),
             person("Arne", "Henningsen", role="ctb"),
             person("Benno", "Puetz", role="ctb"),
             person("Bernhard", "Pfaff", role="ctb"),
             person("Claudio", "Agostinelli", role="ctb"),
             person("Claudius", "Loehnert", role="ctb"),
             person("David", "Mitchell", role="ctb"),
             person("David", "Whiting", role="ctb"),
             person("Fernando da", "Rosa", role="ctb"),
             person("Guido", "Gay", role="ctb"),
             person("Guido", "Schulz", role="ctb"),
             person("Ian", "Fellows", role="ctb"),
             person("Jeff", "Laake", role="ctb"),
             person("John", "Walker", role="ctb"),
             person("Jun", "Yan", role="ctb"),
             person("Liviu", "Andronic", role="ctb"),
             person("Markus", "Loecher", role="ctb"),
             person("Martin", "Gubri", role="ctb"),
             person("Matthieu", "Stigler", role="ctb"),
             person("Robert", "Castelo", role="ctb"),
             person("Seth", "Falcon", role="ctb"),
             person("Stefan", "Edwards", role="ctb"),
             person("Sven", "Garbade", role="ctb"),
             person("Uwe", "Ligges", role="ctb"))
 xtable: David Scott <d.scott@auckland.ac.nz>
 xtable: stats, utils
 xtable: knitr, plm, zoo, survival
 xtable: knitr
 xtable: Coerce data to LaTeX and HTML tables.
 xtable: http://xtable.r-forge.r-project.org/
 xtable: R (>= 2.10.0)
 xtable: GPL (>= 2)
 xtable: CRAN
 xtable: no
 xtable: 2019-04-21 10:56:51 UTC; dsco036
 xtable: David B. Dahl [aut],
  David Scott [aut, cre],
  Charles Roosen [aut],
  Arni Magnusson [aut],
  Jonathan Swinton [aut],
  Ajay Shah [ctb],
  Arne Henningsen [ctb],
  Benno Puetz [ctb],
  Bernhard Pfaff [ctb],
  Claudio Agostinelli [ctb],
  Claudius Loehnert [ctb],
  David Mitchell [ctb],
  David Whiting [ctb],
  Fernando da Rosa [ctb],
  Guido Gay [ctb],
  Guido Schulz [ctb],
  Ian Fellows [ctb],
  Jeff Laake [ctb],
  John Walker [ctb],
  Jun Yan [ctb],
  Liviu Andronic [ctb],
  Markus Loecher [ctb],
  Martin Gubri [ctb],
  Matthieu Stigler [ctb],
  Robert Castelo [ctb],
  Seth Falcon [ctb],
  Stefan Edwards [ctb],
  Sven Garbade [ctb],
  Uwe Ligges [ctb]
 xtable: 2019-04-21 12:20:03 UTC
 xtable: R 4.2.3; ; 2023-06-19 01:10:04 UTC; windows
 

 magrittr: Package
 magrittr: magrittr
 magrittr: A Forward-Pipe Operator for R
 magrittr: 2.0.3
 magrittr: c(
    person("Stefan Milton", "Bache", , "stefan@stefanbache.dk", role = c("aut", "cph"),
           comment = "Original author and creator of magrittr"),
    person("Hadley", "Wickham", , "hadley@rstudio.com", role = "aut"),
    person("Lionel", "Henry", , "lionel@rstudio.com", role = "cre"),
    person("RStudio", role = c("cph", "fnd"))
  )
 magrittr: Provides a mechanism for chaining commands with a new
    forward-pipe operator, %>%. This operator will forward a value, or the
    result of an expression, into the next function call/expression.
    There is flexible support for the type of right-hand side expressions.
    For more information, see package vignette.  To quote Rene Magritte,
    "Ceci n'est pas un pipe."
 magrittr: MIT + file LICENSE
 magrittr: https://magrittr.tidyverse.org,
https://github.com/tidyverse/magrittr
 magrittr: https://github.com/tidyverse/magrittr/issues
 magrittr: R (>= 3.4.0)
 magrittr: covr, knitr, rlang, rmarkdown, testthat
 magrittr: knitr
 magrittr: Yes
 magrittr: tidyverse/tidytemplate
 magrittr: UTF-8
 magrittr: 7.1.2
 magrittr: yes
 magrittr: 2022-03-29 09:34:37 UTC; lionel
 magrittr: Stefan Milton Bache [aut, cph] (Original author and creator of
    magrittr),
  Hadley Wickham [aut],
  Lionel Henry [cre],
  RStudio [cph, fnd]
 magrittr: Lionel Henry <lionel@rstudio.com>
 magrittr: CRAN
 magrittr: 2022-03-30 07:30:09 UTC
 magrittr: R 4.2.1; x86_64-w64-mingw32; 2022-10-09 00:43:12 UTC; windows
 magrittr: ucrt
 magrittr: x64
 

 datasets: datasets
 datasets: 4.2.1
 datasets: base
 datasets: The R Datasets Package
 datasets: R Core Team and contributors worldwide
 datasets: R Core Team <do-use-Contact-address@r-project.org>
 datasets: R-help mailing list <r-help@r-project.org>
 datasets: Base R datasets.
 datasets: Part of R 4.2.1
 datasets: R 4.2.1; ; 2022-06-23 09:32:56 UTC; windows
 

 rlang: rlang
 rlang: 1.1.1
 rlang: Functions for Base Types and Core R and 'Tidyverse' Features
 rlang: A toolbox for working with base types, core R features
  like the condition system, and core 'Tidyverse' features like tidy
  evaluation.
 rlang: c(
    person("Lionel", "Henry", ,"lionel@posit.co", c("aut", "cre")),
    person("Hadley", "Wickham", ,"hadley@posit.co", "aut"),
    person(given = "mikefc",
           email = "mikefc@coolbutuseless.com", 
           role = "cph", 
           comment = "Hash implementation based on Mike's xxhashlite"),
    person(given = "Yann",
           family = "Collet",
           role = "cph", 
           comment = "Author of the embedded xxHash library"),
    person(given = "Posit, PBC", role = c("cph", "fnd"))
    )
 rlang: MIT + file LICENSE
 rlang: true
 rlang: true
 rlang: R (>= 3.5.0)
 rlang: utils
 rlang: cli (>= 3.1.0), covr, crayon, fs, glue, knitr, magrittr,
methods, pillar, rmarkdown, stats, testthat (>= 3.0.0), tibble,
usethis, vctrs (>= 0.2.3), withr
 rlang: winch
 rlang: UTF-8
 rlang: 7.2.3
 rlang: https://rlang.r-lib.org, https://github.com/r-lib/rlang
 rlang: https://github.com/r-lib/rlang/issues
 rlang: 3
 rlang: dplyr, tidyverse/tidytemplate
 rlang: yes
 rlang: 2023-04-28 10:48:43 UTC; lionel
 rlang: Lionel Henry [aut, cre],
  Hadley Wickham [aut],
  mikefc [cph] (Hash implementation based on Mike's xxhashlite),
  Yann Collet [cph] (Author of the embedded xxHash library),
  Posit, PBC [cph, fnd]
 rlang: Lionel Henry <lionel@posit.co>
 rlang: CRAN
 rlang: 2023-04-28 22:30:03 UTC
 rlang: R 4.2.3; x86_64-w64-mingw32; 2023-05-26 01:11:52 UTC; windows
 rlang: ucrt
 rlang: x64
 

 utils: utils
 utils: 4.2.1
 utils: base
 utils: The R Utils Package
 utils: R Core Team and contributors worldwide
 utils: R Core Team <do-use-Contact-address@r-project.org>
 utils: R-help mailing list <r-help@r-project.org>
 utils: R utility functions.
 utils: Part of R 4.2.1
 utils: methods, xml2, commonmark, knitr
 utils: yes
 utils: R 4.2.1; x86_64-w64-mingw32; 2022-06-23 09:28:49 UTC; windows
 utils: ucrt
 

 cli: cli
 cli: Helpers for Developing Command Line Interfaces
 cli: 3.4.1
 cli: c(
    person("Gábor", "Csárdi", , "csardi.gabor@gmail.com", role = c("aut", "cre")),
    person("Hadley", "Wickham", role = "ctb"),
    person("Kirill", "Müller", role = "ctb"),
    person("RStudio", role = c("cph", "fnd"))
  )
 cli: A suite of tools to build attractive command line interfaces
    ('CLIs'), from semantic elements: headings, lists, alerts, paragraphs,
    etc. Supports custom themes via a 'CSS'-like language. It also
    contains a number of lower level 'CLI' elements: rules, boxes, trees,
    and 'Unicode' symbols with 'ASCII' alternatives. It support ANSI
    colors and text styles as well.
 cli: MIT + file LICENSE
 cli: https://cli.r-lib.org, https://github.com/r-lib/cli#readme
 cli: https://github.com/r-lib/cli/issues
 cli: R (>= 3.4)
 cli: utils
 cli: callr, covr, digest, glue (>= 1.6.0), grDevices, htmltools,
htmlwidgets, knitr, methods, mockery, processx, ps (>=
1.3.4.9000), rlang (>= 1.0.2.9003), rmarkdown, rprojroot,
rstudioapi, testthat, tibble, whoami, withr
 cli: r-lib/asciicast, bench, brio, cpp11, decor, desc,
fansi, sessioninfo, tidyverse/tidytemplate, usethis, vctrs
 cli: 3
 cli: UTF-8
 cli: 7.2.1.9000
 cli: yes
 cli: 2022-09-22 18:05:14 UTC; gaborcsardi
 cli: Gábor Csárdi [aut, cre],
  Hadley Wickham [ctb],
  Kirill Müller [ctb],
  RStudio [cph, fnd]
 cli: Gábor Csárdi <csardi.gabor@gmail.com>
 cli: CRAN
 cli: 2022-09-23 11:20:05 UTC
 cli: R 4.2.1; x86_64-w64-mingw32; 2022-10-09 00:44:20 UTC; windows
 cli: ucrt
 cli: x64
 

 promises: promises
 promises: Package
 promises: Abstractions for Promise-Based Asynchronous Programming
 promises: 1.2.0.1
 promises: c(
      person("Joe", "Cheng", email = "joe@rstudio.com", role = c("aut", "cre")),
      person("RStudio", role = c("cph", "fnd"))
    )
 promises: Provides fundamental abstractions for doing asynchronous programming
    in R using promises. Asynchronous programming is useful for allowing a single
    R process to orchestrate multiple tasks in the background while also attending
    to something else. Semantics are similar to 'JavaScript' promises, but with a
    syntax that is idiomatic R.
 promises: MIT + file LICENSE
 promises: R6, Rcpp, later, rlang, stats, magrittr
 promises: testthat, future (>= 1.21.0), fastmap (>= 1.1.0), purrr,
knitr, rmarkdown, vembedr, spelling
 promises: later, Rcpp
 promises: 7.1.1
 promises: UTF-8
 promises: true
 promises: knitr
 promises: https://rstudio.github.io/promises/,
https://github.com/rstudio/promises
 promises: https://github.com/rstudio/promises/issues
 promises: en-US
 promises: yes
 promises: 2021-02-11 18:18:47 UTC; barret
 promises: Joe Cheng [aut, cre],
  RStudio [cph, fnd]
 promises: Joe Cheng <joe@rstudio.com>
 promises: CRAN
 promises: 2021-02-11 19:00:02 UTC
 promises: R 4.2.2; x86_64-w64-mingw32; 2022-11-10 03:26:09 UTC; windows
 promises: ucrt
 promises: x64
 

 DT: DT
 DT: Package
 DT: A Wrapper of the JavaScript Library 'DataTables'
 DT: 0.28
 DT: c(
    person("Yihui", "Xie", email = "xie@yihui.name", role = c("aut", "cre")),
    person("Joe", "Cheng", role = "aut"),
    person("Xianying", "Tan", role = "aut"),
    person("JJ", "Allaire", role = "ctb"),
    person("Maximilian", "Girlich", role = "ctb"),
    person("Greg", "Freedman Ellis", role = "ctb"),
    person("Johannes", "Rauh", role = "ctb"),
    person("SpryMedia Limited", role = c("ctb", "cph"), comment = "DataTables in htmlwidgets/lib"),
    person("Brian", "Reavis", role = c("ctb", "cph"), comment = "selectize.js in htmlwidgets/lib"),
    person("Leon", "Gersen", role = c("ctb", "cph"), comment = "noUiSlider in htmlwidgets/lib"),
    person("Bartek", "Szopka", role = c("ctb", "cph"), comment = "jquery.highlight.js in htmlwidgets/lib"),
    person("Alex", "Pickering", role = c("ctb")),
    person("William", "Holmes", role = c("ctb")),
    person("Mikko", "Marttila", role = c("ctb")),
    person("Andres", "Quintero", role = c("ctb")),
    person("Stéphane", "Laurent", role = c("ctb")),
    person(given = "Posit Software, PBC", role = c("cph", "fnd"))
    )
 DT: Yihui Xie <xie@yihui.name>
 DT: Data objects in R can be rendered as HTML tables using the
    JavaScript library 'DataTables' (typically via R Markdown or Shiny). The
    'DataTables' library has been included in this R package. The package name
    'DT' is an abbreviation of 'DataTables'.
 DT: https://github.com/rstudio/DT
 DT: https://github.com/rstudio/DT/issues
 DT: GPL-3 | file LICENSE
 DT: htmltools (>= 0.3.6), htmlwidgets (>= 1.3), jsonlite (>=
0.9.16), magrittr, crosstalk, jquerylib, promises
 DT: knitr (>= 1.8), rmarkdown, shiny (>= 1.6), bslib, future,
testit, tibble
 DT: knitr
 DT: 7.2.3
 DT: UTF-8
 DT: no
 DT: 2023-05-17 13:56:11 UTC; yihui
 DT: Yihui Xie [aut, cre],
  Joe Cheng [aut],
  Xianying Tan [aut],
  JJ Allaire [ctb],
  Maximilian Girlich [ctb],
  Greg Freedman Ellis [ctb],
  Johannes Rauh [ctb],
  SpryMedia Limited [ctb, cph] (DataTables in htmlwidgets/lib),
  Brian Reavis [ctb, cph] (selectize.js in htmlwidgets/lib),
  Leon Gersen [ctb, cph] (noUiSlider in htmlwidgets/lib),
  Bartek Szopka [ctb, cph] (jquery.highlight.js in htmlwidgets/lib),
  Alex Pickering [ctb],
  William Holmes [ctb],
  Mikko Marttila [ctb],
  Andres Quintero [ctb],
  Stéphane Laurent [ctb],
  Posit Software, PBC [cph, fnd]
 DT: CRAN
 DT: 2023-05-18 11:22:37 UTC
 DT: R 4.2.3; ; 2023-05-26 02:53:42 UTC; windows
 

 graphics: graphics
 graphics: 4.2.1
 graphics: base
 graphics: The R Graphics Package
 graphics: R Core Team and contributors worldwide
 graphics: R Core Team <do-use-Contact-address@r-project.org>
 graphics: R-help mailing list <r-help@r-project.org>
 graphics: R functions for base graphics.
 graphics: grDevices
 graphics: Part of R 4.2.1
 graphics: yes
 graphics: R 4.2.1; x86_64-w64-mingw32; 2022-06-23 09:30:25 UTC; windows
 graphics: ucrt
 

 ellipsis: ellipsis
 ellipsis: 0.3.2
 ellipsis: Tools for Working with ...
 ellipsis: The ellipsis is a powerful tool for extending functions. Unfortunately 
    this power comes at a cost: misspelled arguments will be silently ignored. 
    The ellipsis package provides a collection of functions to catch problems
    and alert the user.
 ellipsis: c(
      person("Hadley", "Wickham", , "hadley@rstudio.com", role = c("aut", "cre")),
      person("RStudio", role = "cph")
    )
 ellipsis: MIT + file LICENSE
 ellipsis: UTF-8
 ellipsis: 7.1.1
 ellipsis: https://ellipsis.r-lib.org, https://github.com/r-lib/ellipsis
 ellipsis: https://github.com/r-lib/ellipsis/issues
 ellipsis: R (>= 3.2)
 ellipsis: rlang (>= 0.3.0)
 ellipsis: covr, testthat
 ellipsis: yes
 ellipsis: 2021-04-29 12:06:44 UTC; lionel
 ellipsis: Hadley Wickham [aut, cre],
  RStudio [cph]
 ellipsis: Hadley Wickham <hadley@rstudio.com>
 ellipsis: CRAN
 ellipsis: 2021-04-29 12:40:02 UTC
 ellipsis: R 4.2.1; x86_64-w64-mingw32; 2022-10-09 01:34:55 UTC; windows
 ellipsis: ucrt
 ellipsis: x64
 

 shinyjs: shinyjs
 shinyjs: Easily Improve the User Experience of Your Shiny Apps in Seconds
 shinyjs: 2.1.0
 shinyjs: person("Dean", "Attali", 
    email = "daattali@gmail.com",
    role = c("aut", "cre"),
    comment= c(ORCID="0000-0002-5645-3493"))
 shinyjs: Perform common useful JavaScript operations in Shiny apps that will
    greatly improve your apps without having to know any JavaScript. Examples
    include: hiding an element, disabling an input, resetting an input back to
    its original value, delaying code execution by a few seconds, and many more
    useful functions for both the end user and the developer. 'shinyjs' can also
    be used to easily call your own custom JavaScript functions from R.
 shinyjs: https://deanattali.com/shinyjs/
 shinyjs: https://github.com/daattali/shinyjs/issues
 shinyjs: R (>= 3.1.0)
 shinyjs: digest (>= 0.6.8), jsonlite, shiny (>= 1.0.0)
 shinyjs: htmltools (>= 0.2.9), knitr (>= 1.7), rmarkdown, shinyAce,
shinydisconnect, testthat (>= 0.9.1)
 shinyjs: MIT + file LICENSE
 shinyjs: knitr
 shinyjs: 7.1.1
 shinyjs: UTF-8
 shinyjs: no
 shinyjs: 2021-12-21 11:32:22 UTC; Dean-X1C
 shinyjs: Dean Attali [aut, cre] (<https://orcid.org/0000-0002-5645-3493>)
 shinyjs: Dean Attali <daattali@gmail.com>
 shinyjs: CRAN
 shinyjs: 2021-12-23 10:10:02 UTC
 shinyjs: R 4.2.3; ; 2023-10-18 02:55:29 UTC; windows
 

 base: base
 base: 4.2.1
 base: base
 base: The R Base Package
 base: R Core Team and contributors worldwide
 base: R Core Team <do-use-Contact-address@r-project.org>
 base: R-help mailing list <r-help@r-project.org>
 base: Base R functions.
 base: Part of R 4.2.1
 base: methods
 base: R 4.2.1; ; 2022-06-23 09:35:22 UTC; windows
 

 htmlwidgets: htmlwidgets
 htmlwidgets: Package
 htmlwidgets: HTML Widgets for R
 htmlwidgets: 1.5.4
 htmlwidgets: c(
    person("Ramnath", "Vaidyanathan", role = c("aut", "cph")),
    person("Yihui", "Xie", role = c("aut")),
    person("JJ", "Allaire", role = c("aut")),
    person("Joe", "Cheng", role = c("aut"), email = "joe@rstudio.com"),
    person("Carson", "Sievert", role = c("aut", "cre"), email = "carson@rstudio.com", comment = c(ORCID = "0000-0002-4958-2844")),
    person("Kenton", "Russell", role = c("aut", "cph")),
    person("Ellis", "Hughes", role = c("ctb")),
    person(family = "RStudio", role = "cph")
    )
 htmlwidgets: A framework for creating HTML widgets that render in various
    contexts including the R console, 'R Markdown' documents, and 'Shiny'
    web applications.
 htmlwidgets: MIT + file LICENSE
 htmlwidgets: knitr
 htmlwidgets: grDevices, htmltools (>= 0.3), jsonlite (>= 0.9.16), yaml
 htmlwidgets: knitr (>= 1.8), rmarkdown, testthat
 htmlwidgets: shiny (>= 1.1)
 htmlwidgets: https://github.com/ramnathv/htmlwidgets
 htmlwidgets: https://github.com/ramnathv/htmlwidgets/issues
 htmlwidgets: 7.1.1
 htmlwidgets: no
 htmlwidgets: 2021-09-08 13:21:35 UTC; cpsievert
 htmlwidgets: Ramnath Vaidyanathan [aut, cph],
  Yihui Xie [aut],
  JJ Allaire [aut],
  Joe Cheng [aut],
  Carson Sievert [aut, cre] (<https://orcid.org/0000-0002-4958-2844>),
  Kenton Russell [aut, cph],
  Ellis Hughes [ctb],
  RStudio [cph]
 htmlwidgets: Carson Sievert <carson@rstudio.com>
 htmlwidgets: CRAN
 htmlwidgets: 2021-09-08 14:00:02 UTC
 htmlwidgets: R 4.2.2; ; 2022-11-03 03:05:36 UTC; windows
 

 shiny: shiny
 shiny: Package
 shiny: Web Application Framework for R
 shiny: 1.7.3
 shiny: c(
    person("Winston", "Chang", role = c("aut", "cre"), email = "winston@rstudio.com", comment = c(ORCID = "0000-0002-1576-2126")),
    person("Joe", "Cheng", role = "aut", email = "joe@rstudio.com"),
    person("JJ", "Allaire", role = "aut", email = "jj@rstudio.com"),
    person("Carson", "Sievert", role = "aut", email = "carson@rstudio.com", comment = c(ORCID = "0000-0002-4958-2844")),
    person("Barret", "Schloerke", role = "aut", email = "barret@rstudio.com", comment = c(ORCID = "0000-0001-9986-114X")),
    person("Yihui", "Xie", role = "aut", email = "yihui@rstudio.com"),
    person("Jeff", "Allen", role = "aut", email = "jeff@rstudio.com"),
    person("Jonathan", "McPherson", role = "aut", email = "jonathan@rstudio.com"),
    person("Alan", "Dipert", role = "aut"),
    person("Barbara", "Borges", role = "aut"),
    person(family = "RStudio", role = "cph"),
    person(family = "jQuery Foundation", role = "cph",
    comment = "jQuery library and jQuery UI library"),
    person(family = "jQuery contributors", role = c("ctb", "cph"),
    comment = "jQuery library; authors listed in inst/www/shared/jquery-AUTHORS.txt"),
    person(family = "jQuery UI contributors", role = c("ctb", "cph"),
    comment = "jQuery UI library; authors listed in inst/www/shared/jqueryui/AUTHORS.txt"),
    person("Mark", "Otto", role = "ctb",
    comment = "Bootstrap library"),
    person("Jacob", "Thornton", role = "ctb",
    comment = "Bootstrap library"),
    person(family = "Bootstrap contributors", role = "ctb",
    comment = "Bootstrap library"),
    person(family = "Twitter, Inc", role = "cph",
    comment = "Bootstrap library"),
    person("Prem Nawaz", "Khan", role = "ctb",
    comment = "Bootstrap accessibility plugin"),
    person("Victor", "Tsaran", role = "ctb",
    comment = "Bootstrap accessibility plugin"),
    person("Dennis", "Lembree", role = "ctb",
    comment = "Bootstrap accessibility plugin"),
    person("Srinivasu", "Chakravarthula", role = "ctb",
    comment = "Bootstrap accessibility plugin"),
    person("Cathy", "O'Connor", role = "ctb",
    comment = "Bootstrap accessibility plugin"),
    person(family = "PayPal, Inc", role = "cph",
    comment = "Bootstrap accessibility plugin"),
    person("Stefan", "Petre", role = c("ctb", "cph"),
    comment = "Bootstrap-datepicker library"),
    person("Andrew", "Rowls", role = c("ctb", "cph"),
    comment = "Bootstrap-datepicker library"),
    person("Brian", "Reavis", role = c("ctb", "cph"),
    comment = "selectize.js library"),
    person("Salmen", "Bejaoui", role = c("ctb", "cph"),
    comment = "selectize-plugin-a11y library"),
    person("Denis", "Ineshin", role = c("ctb", "cph"),
    comment = "ion.rangeSlider library"),
    person("Sami", "Samhuri", role = c("ctb", "cph"),
    comment = "Javascript strftime library"),
    person(family = "SpryMedia Limited", role = c("ctb", "cph"),
    comment = "DataTables library"),
    person("John", "Fraser", role = c("ctb", "cph"),
    comment = "showdown.js library"),
    person("John", "Gruber", role = c("ctb", "cph"),
    comment = "showdown.js library"),
    person("Ivan", "Sagalaev", role = c("ctb", "cph"),
    comment = "highlight.js library"),
    person(family = "R Core Team", role = c("ctb", "cph"),
    comment = "tar implementation from R")
    )
 shiny: Makes it incredibly easy to build interactive web
    applications with R. Automatic "reactive" binding between inputs and
    outputs and extensive prebuilt widgets make it possible to build
    beautiful, responsive, and powerful applications with minimal effort.
 shiny: GPL-3 | file LICENSE
 shiny: R (>= 3.0.2), methods
 shiny: utils, grDevices, httpuv (>= 1.5.2), mime (>= 0.3), jsonlite
(>= 0.9.16), xtable, fontawesome (>= 0.4.0), htmltools (>=
0.5.2), R6 (>= 2.0), sourcetools, later (>= 1.0.0), promises
(>= 1.1.0), tools, crayon, rlang (>= 0.4.10), fastmap (>=
1.1.0), withr, commonmark (>= 1.7), glue (>= 1.3.2), bslib (>=
0.3.0), cachem, ellipsis, lifecycle (>= 0.2.0)
 shiny: datasets, Cairo (>= 1.5-5), testthat (>= 3.0.0), knitr (>=
1.6), markdown, rmarkdown, ggplot2, reactlog (>= 1.0.0),
magrittr, yaml, future, dygraphs, ragg, showtext, sass
 shiny: https://shiny.rstudio.com/
 shiny: https://github.com/rstudio/shiny/issues
 shiny: 'globals.R' 'app-state.R' 'app_template.R' 'bind-cache.R'
'bind-event.R' 'bookmark-state-local.R' 'bookmark-state.R'
'bootstrap-deprecated.R' 'bootstrap-layout.R' 'conditions.R'
'map.R' 'utils.R' 'bootstrap.R' 'cache-utils.R' 'deprecated.R'
'devmode.R' 'diagnose.R' 'fileupload.R' 'graph.R' 'reactives.R'
'reactive-domains.R' 'history.R' 'hooks.R' 'html-deps.R'
'image-interact-opts.R' 'image-interact.R' 'imageutils.R'
'input-action.R' 'input-checkbox.R' 'input-checkboxgroup.R'
'input-date.R' 'input-daterange.R' 'input-file.R'
'input-numeric.R' 'input-password.R' 'input-radiobuttons.R'
'input-select.R' 'input-slider.R' 'input-submit.R'
'input-text.R' 'input-textarea.R' 'input-utils.R'
'insert-tab.R' 'insert-ui.R' 'jqueryui.R' 'knitr.R'
'middleware-shiny.R' 'middleware.R' 'timer.R' 'shiny.R'
'mock-session.R' 'modal.R' 'modules.R' 'notifications.R'
'priorityqueue.R' 'progress.R' 'react.R' 'reexports.R'
'render-cached-plot.R' 'render-plot.R' 'render-table.R'
'run-url.R' 'runapp.R' 'serializers.R'
'server-input-handlers.R' 'server-resource-paths.R' 'server.R'
'shiny-options.R' 'shiny-package.R' 'shinyapp.R' 'shinyui.R'
'shinywrappers.R' 'showcase.R' 'snapshot.R' 'staticimports.R'
'tar.R' 'test-export.R' 'test-server.R' 'test.R'
'update-input.R' 'utils-lang.R' 'version_bs_date_picker.R'
'version_ion_range_slider.R' 'version_jquery.R'
'version_selectize.R' 'version_strftime.R' 'viewer.R'
 shiny: 7.2.1
 shiny: UTF-8
 shiny: lifecycle
 shiny: 3
 shiny: shinytest2
 shiny: no
 shiny: 2022-10-25 16:47:45 UTC; jcheng
 shiny: Winston Chang [aut, cre] (<https://orcid.org/0000-0002-1576-2126>),
  Joe Cheng [aut],
  JJ Allaire [aut],
  Carson Sievert [aut] (<https://orcid.org/0000-0002-4958-2844>),
  Barret Schloerke [aut] (<https://orcid.org/0000-0001-9986-114X>),
  Yihui Xie [aut],
  Jeff Allen [aut],
  Jonathan McPherson [aut],
  Alan Dipert [aut],
  Barbara Borges [aut],
  RStudio [cph],
  jQuery Foundation [cph] (jQuery library and jQuery UI library),
  jQuery contributors [ctb, cph] (jQuery library; authors listed in
    inst/www/shared/jquery-AUTHORS.txt),
  jQuery UI contributors [ctb, cph] (jQuery UI library; authors listed in
    inst/www/shared/jqueryui/AUTHORS.txt),
  Mark Otto [ctb] (Bootstrap library),
  Jacob Thornton [ctb] (Bootstrap library),
  Bootstrap contributors [ctb] (Bootstrap library),
  Twitter, Inc [cph] (Bootstrap library),
  Prem Nawaz Khan [ctb] (Bootstrap accessibility plugin),
  Victor Tsaran [ctb] (Bootstrap accessibility plugin),
  Dennis Lembree [ctb] (Bootstrap accessibility plugin),
  Srinivasu Chakravarthula [ctb] (Bootstrap accessibility plugin),
  Cathy O'Connor [ctb] (Bootstrap accessibility plugin),
  PayPal, Inc [cph] (Bootstrap accessibility plugin),
  Stefan Petre [ctb, cph] (Bootstrap-datepicker library),
  Andrew Rowls [ctb, cph] (Bootstrap-datepicker library),
  Brian Reavis [ctb, cph] (selectize.js library),
  Salmen Bejaoui [ctb, cph] (selectize-plugin-a11y library),
  Denis Ineshin [ctb, cph] (ion.rangeSlider library),
  Sami Samhuri [ctb, cph] (Javascript strftime library),
  SpryMedia Limited [ctb, cph] (DataTables library),
  John Fraser [ctb, cph] (showdown.js library),
  John Gruber [ctb, cph] (showdown.js library),
  Ivan Sagalaev [ctb, cph] (highlight.js library),
  R Core Team [ctb, cph] (tar implementation from R)
 shiny: Winston Chang <winston@rstudio.com>
 shiny: CRAN
 shiny: 2022-10-25 20:50:02 UTC
 shiny: R 4.2.2; ; 2022-11-10 04:31:10 UTC; windows
 

 httpuv: httpuv
 httpuv: Package
 httpuv: UTF-8
 httpuv: HTTP and WebSocket Server Library
 httpuv: 1.6.6
 httpuv: c(
    person("Joe", "Cheng", role = c("aut"), email = "joe@rstudio.com"),
    person("Winston", "Chang", role = c("aut", "cre"), email = "winston@rstudio.com"),
    person(family = "RStudio, PBC", role = "cph"),
    person("Hector", "Corrada Bravo", role = "ctb"),
    person("Jeroen", "Ooms", role = "ctb"),
    person("Andrzej", "Krzemienski", role = "cph", comment = "optional.hpp")
    )
 httpuv: RStudio, PBC; Joyent, Inc.; Nginx Inc.; Igor Sysoev; Niels
Provos; Internet Systems Consortium, Inc.; Alexander Chemeris;
Berkeley Software Design; Google Inc.; Sony Mobile
Communications AB; Alexander Peslyak; Free Software Foundation,
Inc.; X Consortium; Ben Noordhuis; StrongLoop, Inc.; Saúl
Ibarra Corretgé; Bert Belder; Fedor Indutny; libuv project;
Refael Ackermann; Kenneth MacKay; Emergya; Diego Pettenò; xine
project, The Regents of the University of California, Dariusz
Dwornikowski
 httpuv: Provides low-level socket and protocol support for handling
    HTTP and WebSocket requests directly from within R. It is primarily
    intended as a building block for other packages, rather than making it
    particularly easy to create complete web applications using httpuv alone.
    httpuv is built on top of the libuv and http-parser C libraries, both of
    which were developed by Joyent, Inc. (See LICENSE file for libuv and
    http-parser license information.)
 httpuv: GPL (>= 2) | file LICENSE
 httpuv: R (>= 2.15.1)
 httpuv: Rcpp (>= 1.0.7), utils, R6, promises, later (>= 0.8.0)
 httpuv: Rcpp, later
 httpuv: https://github.com/rstudio/httpuv
 httpuv: GNU make, C++11, zlib
 httpuv: 7.2.1
 httpuv: testthat, callr, curl, websocket
 httpuv: 'RcppExports.R' 'httpuv.R' 'random_port.R' 'server.R'
'static_paths.R' 'utils.R'
 httpuv: yes
 httpuv: 2022-09-08 19:10:38 UTC; barret
 httpuv: Joe Cheng [aut],
  Winston Chang [aut, cre],
  RStudio, PBC [cph],
  Hector Corrada Bravo [ctb],
  Jeroen Ooms [ctb],
  Andrzej Krzemienski [cph] (optional.hpp)
 httpuv: Winston Chang <winston@rstudio.com>
 httpuv: CRAN
 httpuv: 2022-09-08 19:42:54 UTC
 httpuv: R 4.2.2; x86_64-w64-mingw32; 2022-11-10 03:58:50 UTC; windows
 httpuv: ucrt
 httpuv: x64
 

 fastmap: fastmap
 fastmap: Fast Data Structures
 fastmap: 1.2.0
 fastmap: c(
    person("Winston", "Chang", email = "winston@posit.co", role = c("aut", "cre")),
    person(given = "Posit Software, PBC", role = c("cph", "fnd")),
    person(given = "Tessil", role = "cph", comment = "hopscotch_map library")
    )
 fastmap: Fast implementation of data structures, including a key-value
    store, stack, and queue. Environments are commonly used as key-value stores
    in R, but every time a new key is used, it is added to R's global symbol
    table, causing a small amount of memory leakage. This can be problematic in
    cases where many different keys are used. Fastmap avoids this memory leak
    issue by implementing the map using data structures in C++.
 fastmap: MIT + file LICENSE
 fastmap: UTF-8
 fastmap: 7.2.3
 fastmap: testthat (>= 2.1.1)
 fastmap: https://r-lib.github.io/fastmap/, https://github.com/r-lib/fastmap
 fastmap: https://github.com/r-lib/fastmap/issues
 fastmap: yes
 fastmap: 2024-05-14 17:54:13 UTC; winston
 fastmap: Winston Chang [aut, cre],
  Posit Software, PBC [cph, fnd],
  Tessil [cph] (hopscotch_map library)
 fastmap: Winston Chang <winston@posit.co>
 fastmap: CRAN
 fastmap: 2024-05-15 09:00:07 UTC
 fastmap: R 4.2.1; x86_64-w64-mingw32; 2024-06-11 20:15:18 UTC; windows
 fastmap: ucrt
 fastmap: x64
 

 compiler: compiler
 compiler: 4.2.1
 compiler: base
 compiler: The R Compiler Package
 compiler: Luke Tierney <luke-tierney@uiowa.edu>
 compiler: R Core Team <do-use-Contact-address@r-project.org>
 compiler: R-help mailing list <r-help@r-project.org>
 compiler: Byte code compiler for R.
 compiler: Part of R 4.2.1
 compiler: R 4.2.1; ; 2022-06-23 09:27:13 UTC; windows
 

 stats: stats
 stats: 4.2.1
 stats: base
 stats: The R Stats Package
 stats: R Core Team and contributors worldwide
 stats: R Core Team <do-use-Contact-address@r-project.org>
 stats: R-help mailing list <r-help@r-project.org>
 stats: R statistical functions.
 stats: Part of R 4.2.1
 stats: utils, grDevices, graphics
 stats: MASS, Matrix, SuppDists, methods, stats4
 stats: yes
 stats: R 4.2.1; x86_64-w64-mingw32; 2022-06-23 09:30:56 UTC; windows
 stats: ucrt
 

 htmltools: Package
 htmltools: htmltools
 htmltools: Tools for HTML
 htmltools: 0.5.8.1
 htmltools: c(
    person("Joe", "Cheng", , "joe@posit.co", role = "aut"),
    person("Carson", "Sievert", , "carson@posit.co", role = c("aut", "cre"),
           comment = c(ORCID = "0000-0002-4958-2844")),
    person("Barret", "Schloerke", , "barret@posit.co", role = "aut",
           comment = c(ORCID = "0000-0001-9986-114X")),
    person("Winston", "Chang", , "winston@posit.co", role = "aut",
           comment = c(ORCID = "0000-0002-1576-2126")),
    person("Yihui", "Xie", , "yihui@posit.co", role = "aut"),
    person("Jeff", "Allen", role = "aut"),
    person("Posit Software, PBC", role = c("cph", "fnd"))
  )
 htmltools: Tools for HTML generation and output.
 htmltools: GPL (>= 2)
 htmltools: https://github.com/rstudio/htmltools,
https://rstudio.github.io/htmltools/
 htmltools: https://github.com/rstudio/htmltools/issues
 htmltools: R (>= 2.14.1)
 htmltools: base64enc, digest, fastmap (>= 1.1.0), grDevices, rlang (>=
1.0.0), utils
 htmltools: Cairo, markdown, ragg, shiny, testthat, withr
 htmltools: knitr
 htmltools: knitr
 htmltools: rstudio/quillt, bench
 htmltools: UTF-8
 htmltools: 7.3.1
 htmltools: 'colors.R' 'fill.R' 'html_dependency.R' 'html_escape.R'
'html_print.R' 'htmltools-package.R' 'images.R' 'known_tags.R'
'selector.R' 'staticimports.R' 'tag_query.R' 'utils.R' 'tags.R'
'template.R'
 htmltools: yes
 htmltools: 2024-04-02 14:26:15 UTC; cpsievert
 htmltools: Joe Cheng [aut],
  Carson Sievert [aut, cre] (<https://orcid.org/0000-0002-4958-2844>),
  Barret Schloerke [aut] (<https://orcid.org/0000-0001-9986-114X>),
  Winston Chang [aut] (<https://orcid.org/0000-0002-1576-2126>),
  Yihui Xie [aut],
  Jeff Allen [aut],
  Posit Software, PBC [cph, fnd]
 htmltools: Carson Sievert <carson@posit.co>
 htmltools: CRAN
 htmltools: 2024-04-04 05:03:00 UTC
 htmltools: R 4.2.3; x86_64-w64-mingw32; 2024-04-24 00:58:13 UTC; windows
 htmltools: ucrt
 htmltools: x64
 

 methods: methods
 methods: 4.2.1
 methods: base
 methods: utils, stats
 methods: Formal Methods and Classes
 methods: R Core Team
 methods: R Core Team <do-use-Contact-address@r-project.org>
 methods: R-help mailing list <r-help@r-project.org>
 methods: Formally defined methods and classes for R objects,
  plus other programming tools, as described in the reference.
 methods: John M. Chambers (2008)
``Software for Data Analysis: Programming with R''; Springer NY.
 methods: Part of R 4.2.1
 methods: codetools
 methods: yes
 methods: R 4.2.1; x86_64-w64-mingw32; 2022-06-23 09:33:08 UTC; windows
 methods: ucrt
```

## 3. Deploying the Application

The application can be deployed in two ways:

*    Using shinyapps.io (via RStudio and Secure Token)
*    Using an SSH connection to a local Ubuntu server via VPN

### 3.1 Deploying to shinyapps.io

To deploy the application on shinyapps.io, follow these steps:

Install the shinyapps package if not installed:

```r
install.packages("rsconnect")
```

Authenticate your shinyapps.io account using a secure token:

```r
rsconnect::setAccountInfo(name = "your_username",
                          token = "your_secure_token",
                          secret = "your_secret_key")
```

Deploy the application from RStudio:

```r
    library(rsconnect)
    deployApp(appDir = "/path/to/your/app")
```

The deployment process will generate a URL where the app can be accessed.

Note: Ensure that all necessary dependencies are included in your DESCRIPTION or global.R to avoid missing package errors during deployment.

### 3.2 Deploying via SSH to an Ubuntu Local Server

To deploy the application on a local Ubuntu server over VPN with SSH, follow these steps:

#### 3.2.1 Install Required Software on Ubuntu Server

Update your system:

```
sudo apt update && sudo apt upgrade -y
```

Install R, Shiny Server, and dependencies:

```
    sudo apt install r-base
    wget https://download3.rstudio.org/ubuntu-20.04/x86_64/shiny-server-1.5.20.1002-amd64.deb
    sudo gdebi shiny-server-1.5.20.1002-amd64.deb
```

#### 3.2.2 Secure Connection with SSH

If deploying over VPN, ensure that the server is accessible via SSH:

```
ssh user@your-server-ip
```

Check the connection:

```
ping your-server-ip
```

#### 3.2.3 Deploy the Application

Transfer the app files to the server:

```
scp -r /path/to/your/app user@your-server-ip:/srv/shiny-server/myapp
```

Restart Shiny Server:

```
sudo systemctl restart shiny-server
```

Access the app in a web browser:

```
http://your-server-ip:3838/myapp/
```
