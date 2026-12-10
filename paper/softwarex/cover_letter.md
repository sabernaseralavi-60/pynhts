Dear Editors of SoftwareX,

We submit the manuscript "pynhts: survey-weight-aware Python access to the US National Household Travel Survey" for consideration as an Original Software Publication in SoftwareX.

pynhts is an open-source Python library (BSD 3-Clause licence; GitHub repository https://github.com/sabernaseralavi-60/pynhts with README.md, LICENSE.txt and the source in src/; archived on Zenodo, DOI 10.5281/zenodo.23573454; installable with pip) for the four public-use waves of the US National Household Travel Survey (2001, 2009, 2017 and 2022). It downloads and verifies the official files, joins their tables without silent errors, computes every estimate with the variance method of its wave (jackknife replicate weights for 2001, 2009 and 2017; Taylor linearisation for 2022), maps codes between waves only where their meaning is shown to be the same, and lets analysts state sample rules and missing-value policy as code, with a sample-flow table as output.

The software serves one national survey, but the problem it addresses is general for research based on complex surveys: assumptions such as the base of a percentage, the treatment of skipped questions or the definition of a weekend are rarely stated in papers, yet they move published values by several per cent. The manuscript therefore reports validation as part of the software: 142 of 175 figures printed in official reports reproduce completely, and 22 published studies that use the survey were rebuilt from the public files, with 1,150 printed numbers graded and no rule tuned to reach a number. All of this can be repeated by anyone with the public files.

We state plainly in the Impact section that the package is young: it has no known external users and no publication has used it yet. Its impact is therefore shown through validation and the audit of published studies.

The manuscript follows the SoftwareX OSP template (3,191 words including the abstract; three figures). It has not been published and is not under consideration elsewhere, and both authors have approved its submission. The use of generative AI is declared in the manuscript. The authors declare no competing interests and received no specific funding for this work.

Sincerely,

Seyedsaber Naseralavi (corresponding author)
Department of Civil Engineering, Shahid Bahonar University of Kerman, Kerman 7616914111, Iran
saber_naseralavi@uk.ac.ir

Akram Mazaheri
Department of Civil and Environmental Engineering, Tarbiat Modares University, Tehran 1411944961, Iran
