There is a "native" version of Qiime called MacQiime but it's old and relates to Qiime 1. I experimented with the "conda" installation of Qiime which appears to work pretty well. Conda is actually "miniconda" which provides a "sandboxed" Pyhon environment that is a container for running Qiime (as well as many other applications) and it's support applications. On my Mac I followed [these instructions](https://docs.qiime2.org/2.0.5/install/) from the Qiime 2 site that discuss how to set this up. 

I think this might be better than the Virtualbox installation since the conda based install appears to be native to the Mac itself. This approach can also be used on a Linux box locally or in the cloud. My sense is that if I can get it to work on my older Mac then it should work on the newer Macs although there are somethings that need attention such as getting R bioconductor installed correctly. 

The steps are as follows:

+ Install [miniconda](http://conda.pydata.org/miniconda.html). I suggest miniconda2 to match Python 2.7 which used to be  installed by default on Apple computers. Now it seems to be Python 3 though stick with miniconda2

+ conda create -n qiime2 -c qiime2 python=2.7 qiime q2cli

+ After installing minconda2 then from a terminal line do "conda update conda"

+ Then do: conda create -n qiime2-2017.2 --file https://data.qiime2.org/distro/core/qiime2-2017.2-conda-osx-64.txt

+ Then do: source activate qiime2-2017.2

+ This should allow you to work through the Moving Windows tutorial and/or do general forms of analysis
