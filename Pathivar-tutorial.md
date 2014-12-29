#Getting started PATHiVAR

To start using [PATHiVAR](http://pathivar.babelomics.org/) click on the **Run** button.

![image](images/pathivartut_run.png)

You will be redirected to the form page. In the up-right corner, click on the **Run example** button to launch the example.

![image](images/pathivartut_inputparameters.png)

In the right part of the screen, once the job is launched, a list with the launched jobs will be shown.

![image](images/pathivartut_launchexample.png)

There are four stages for a job: I)Prepared, II)Queued, III)Running and IV)Ready. Once the job has finished, the state "Ready" appears.

![image](images/pathivartut_jobstates.png)

By clicking there, the results page will be loaded. Tissue and conditions selected are shown above the graphic representation. Below the analysis information, the name of the pathways are clickable to represent the results.

![image](images/pathivartut_results.png)

Each clickable pathway will show the modeled pathway extracted from KEGG, in which all the information from the analysis is shown. See the [documentation section](https://github.com/babelomics/pathiways/wiki/Pathivar-documentation) to find more details on how to interpret the results.

#Parameters in the PATHiVAR example

For the example in the PATHiVAR tool, an individual from the [1000 Genome Project](www.1000genomes.org/) (**NA19600**) is selected. The inheritance pattern is **recessive**, which take into account **compound heterozygotes**. Besides, the consequence types included are **splice acceptor variant, splice donor variant, stop gained, stop lost, non synonymous codon and exon variant**. **SIFT and PolyPhen** deleteriousness indexes are included with the default values (0.05 and 0.95 respectively). The selected pathways are **ERBB signaling pathway**, **Calcium signaling pathway**, **Neuroactive ligand-receptor interaction**, **apoptosis**. Finaly, **lung** tissue is selected from the Expression Atlas. 