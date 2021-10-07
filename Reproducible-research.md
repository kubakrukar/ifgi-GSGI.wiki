# Useful overview material

* [Reproducibility knowledge base at WWU](https://confluence.uni-muenster.de/display/r2s2/Reproducible+research%3A+general+material) has tones of **curated** resources.

* [RIOT youtube channel](https://www.youtube.com/c/RIOTScienceClub/videos)

* [The Turing Way ebook](https://the-turing-way.netlify.app/welcome.html)

* [Reproducibility policy at the AGILE conference](https://reproducible-agile.github.io/2021/)

   * ...and [conference proceedings with reproducible-paper badges](https://agile-giss.copernicus.org/articles/)

   * ...and [reproducibility guidelines with useful phrases and minimal-vs-recommended practices](https://osf.io/numa5/)



# Reproducible research GSGI block course in 2021 

* [Five selfish reasons talk by Markowetz](https://youtu.be/S8bU1CyEkRM?t=186)

    * ...and [collaborative notes from that talk](http://go.wwu.de/nh5zv) and [[pdf]](https://github.com/kubakrukar/ifgi-GSGI/blob/main/docs/Reproducible_research_course/2021.10.06_Markowetz_collab_notes.pdf)

* [Miro board with notes from The Turing Way](http://go.wwu.de/4mb5u) and [[png]](https://github.com/kubakrukar/ifgi-GSGI/blob/main/docs/Reproducible_research_course/2021.10.06_TuringWay_MiroBoard.png)

* [Slides from your attempts at reproducing AGILE papers](http://go.wwu.de/xhtf9)

* Making your projects reproducible

    * Jakub's example [OSF repo](https://osf.io/3d97m/) and the [GitHub repo](https://github.com/kubakrukar/sketchmaptypes/tree/main)

    * for R, remember to add 'runtime.txt' and 'install.R' before submitting the repo link to [MyBinder](https://mybinder.org)

    * in order to open the RStudio window in Binder automatically, add this at the end of the binder link: `?urlpath=rstudio`

    * if you're uploading .Rmd files to GitHub you can use `output: github_document` in order to knit into .md files that are rendered by GithHub in the browser (i.e., the reader can see the output without downloading/cloning the repo)

    * there seems to be a bug in MyBinder and `install.R` is not always called automatically. Call `install.R` at the beginning of your script.

* Feedback session: [spreadsheet with links to each other's reproducible OSF/GitHub projects](http://go.wwu.de/lp4jt)

* [Jakub's slides](https://github.com/kubakrukar/ifgi-GSGI/blob/main/docs/Reproducible_research_course/2021.10.0607_Jakubs_slides.pdf)

# Too much information?

Just adopt [this workflow](https://doi.org/10.5964/qcmb.3763) or use [this R package](https://doi.org/10.3233/ds-210031) or put your code on github and paste it to [MyBinder](https://mybinder.org/).