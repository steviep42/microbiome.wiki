There is a "native" version of Qiime called MacQiime but it's old and relates to Qiime 1. I experimented with the "conda" installation of Qiime which appears to work pretty well. Conda is actually "miniconda" which provides a "sandboxed" Pyhon environment that is a container for running Qiime and it's support applications. On my Mac I followed [these instructions](https://docs.qiime2.org/2.0.5/install/) from the Qiime 2 site that discuss how to set this up. 

I think this might be better than the Virtualbox installation since the conda based install appears to be native to the Mac itself. My sense is that if I can get it to work on my older Mac then it should work on the newer MAc although there are somethings that need attention such as getting R bioconductor installed correctly. 

The steps are as follows:

+ Install [miniconda](http://conda.pydata.org/miniconda.html). I suggest miniconda2 to match Python 2.7 which is installed by default on Apple computers

+ Install bioConductor (and R if you haven't already)

+ NOTE it isn't clear that this step is still required given that one can download a self-contained qiime2 environment as indicated below. [These instructions](https://docs.qiime2.org/2.0.5/install/) from the Qiime 2 site discuss how to pull down the correct Qiime 2 and Python 2.7 environment. 
+ After installing minconda2 then from a terminal line do "conda update conda"

+ Then do: conda create -n qiime2-2017.2 --file https://data.qiime2.org/distro/core/qiime2-2017.2-conda-osx-64.txt

+ Then do: source activate qiime2-2017.2

+ This should allow you to work through the Moving Windows tutorial
