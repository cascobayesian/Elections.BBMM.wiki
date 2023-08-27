
### How to get started

We'll start by assuming you have some referendum data from a set of ballot questions in some political domain of interest. For instance, the example data set we'll be looking at is the referendum results from Portland, Maine's twelve voting precincts from 2011-2016. This comes to 23 questions in total. This file is ````PortlandME_ref_example.csv```` and can be found in the ````Data/PortlandMaine.Ref```` folder. 

* If you're working with your own data, you'll need to get the data organized according to the specifications below so go on to the **File Organization** section.

* If you'd just like work through the example, you can work with the Portland, Maine data and skip ahead to the **Running the Model** section.

#### File Organization 

In order for the data to be used, it has to be organized with rows corresponding to districts (here, voting precincts) and columns corresponding to vote totals. Let's denote that there are $N$ districts (here 12). The first column is the district names. For the remaining columns, they are arranged to present all of the yes/no vote totals for each question in each district.

Suppose there are $Q$ questions, then each question has two columns: one for the 'yes' vote and one for the 'no' vote. (In principle the model can handle blank votes as well but those are recorded so inconsistently as to make them impractical in most contexts.) These constitute columns in the data matrix so that we have alternating 'yes' and 'no' counts for each question. Each entry is comma-separated from the 

At the end of the organization process there are $N+1$ rows -- the header and the N districts (so here that's 13 rows) and $2\cdot Q+1$ columns. As a visual aid, for the Portland this looks like:

[Portland, Maine data](﻿﻿https://www.dropbox.com/scl/fi/rn7a5hyt0hecn1k8h9nn8/portland_data.png?rlkey=7v1t0apjg932y8605d012a5ft&dl=0)


#### Missing values

Missing values are inevitable. Up to some limitations of sparseness, the model can missing values quite easily. Just make the entry NA whenever applicable. 

### Running the Model


#### Control file

The current version of the algorithm uses a control file to specify the input and output files (the data set and the results of the MCMC, respectively)
