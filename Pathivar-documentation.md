# Background
PATHiVAR estimates the functional impact that mutations have over the human signalling network. It directly analyses **VCF** files, extract the damaging mutations, locate them over the **signalling pathways** in the selected **tissue** (with the appropriate expression pattern) and provides a comprehensive, graphic and interactive view of the predicted **signal transduction probabilities** across the different signalling pathways. PATHiVar uses a boolean model (derived from the probabilistic model used by [Sebastian-Leon et al, 2013](http://nar.oxfordjournals.org/content/early/2013/06/08/nar.gkt451.short); [2014](http://www.biomedcentral.com/1752-0509/8/121)) that estimates the probabilities of signal transduction across signalling pathways from the corresponding values of gene expression. 

Signalling pathways are taken from [KEGG](http://www.genome.jp/kegg/pathway.html). Gene or protein expression values in different tissues are taken from the [Expression atlas](http://www.ebi.ac.uk/gxa/home) and the [Human Protein Atlas](http://www.proteinatlas.org/), respectively.

# Input Data
The input data are standard [VCF](http://en.wikipedia.org/wiki/Variant_Call_Format) files. To select the input VCF file, click on the button **Select VCF file**. It will open the input file window (see below) that displays the **STUDIES** workspace at the server, where different data can be uploaded and results can be stored. 

![image](images/VCFfile-img.png)

If the VCF file is already in the server it will appear in the **STUDIES** workspace. If not it must be fistly uploaded from your local desktop(see below). There are two default folders: Data and analysis, but new folders can be created by clicking the **+New Folder** button.

## Uploading VCF files from your local desktop

If the VCF file is not in the folder yet, it must be uploaded. To do so, click on the button **Upload** and then in the **Choose file** button, that will popu up a file selector window, with which the local desktop can be explored.

![image](images/VCFfileUpload-img.png)

Once the file has been selected click on the **Upload** button under the file selected.

## Selecting sample from a multi-sample VCF
When the VCF file uploaded contains more than one sample, the sample to be analysed can be selected using this option.

![image](images/SampleName-img.png)

Only one sample can be analysed at a time.

# Defining the analysis
## Inheritance pattern
**Recessive inheritance** means both genes in a pair must be defective to cause the phenotype (typically disease). Samples with only one defective gene in the pair are considered carriers but do not develop the phenotype. **Dominant inheritance** means that the phenotype arises with only one defective gene. 

When both alleles of a gene harbor mutations, but the mutations are different (and deleterious), these mutations cause **compound heterozygous** and the sample will show the fenotype like in the case of an homozygote. PATHiVar allows considering this type of effect.

![image](images/inheritance-img.png)

## Consequence types
Each mutation found in the uploaded VCF have a predicted effect depending on their relative location inside or outside of transcripts. The set of consequence terms, defined by the [Sequence Ontology](http://www.sequenceontology.org/), that can be currently assigned to each variant or mutation is shown in the ENSEMBL [consequence types table](http://www.ensembl.org/info/genome/variation/predicted_data.html). The consequence types to be taken into account can be selected here. The consequence types with more deleterious potential (splice_acceptor_variant, splice_donor_variant, stop_gained, stop_lost and non_synonymous_codon) are selected by default.

![image](images/Consequence-img.png)

## Prediction of the impact of mutations
Typically, stop loss, stop gain and splicing disrupting variants are considered damaging mutations. The impact and damaging effect of non-synonymous variants on the functionality of the affected protein can be predicted by computing SIFT ([Kumar et al 2009](http://www.nature.com/nprot/journal/v4/n7/abs/nprot.2009.86.html)) and Polyphen ([Ramentsky et al., 2002](http://nar.oxfordjournals.org/content/30/17/3894.short)) damage scores. This prediction can be extended outside the coding regions using the phastCons ([Siepel et al., 2005](http://genome.cshlp.org/content/15/8/1034.short)) conservation score. By default, variants with a phastCons conservation score higher than 200, a SIFT score lower than 0.05 or a Polyphen score higher than 0.95 are considered as damaging. The threshold value can be changed by the user.

![image](images/scores-img.png)

The pathogenicity indexes are taken from [CellBase](http://nar.oxfordjournals.org/content/40/W1/W609.short). The current versions of the databases used for the annotation can be consulted [here](https://github.com/opencb/cellbase/wiki/Data-Sources-and-Species). 

## Pathways
The pathways over which the impact of the mutations found in the VCF uploaded that are deleterious according the thresholds defined above must be selected here. **Select all** and **deselect all** buttons can help in multiple selections. At least one pathway must be selected.

The definitions of signalling pathways used here are taken from [KEGG](http://www.genome.jp/kegg/pathway.html). 

![image](images/Pathway-img.png)

## Tissue
Finally, the pattern of gene expression must be taken from the tissue of interest. Deleterious mutations affecting genes that are not expressed in the tissue of interest are irrelevant for signalling in this particular tissue. Gene or protein expression values in different tissues are taken from the [Expression atlas](http://www.ebi.ac.uk/gxa/home) and the [Human Protein Atlas](http://www.proteinatlas.org/), respectively, and can be selected with the corresponding buttons.

![image](images/Tissues-img.png)

The **Additional gene list** allows including in the model genes not present in the tissue. In this box a list of gene identifiers can be provided.

![image](images/Tissues-aditional-img.png)

Modeling other tissues or different conditions not represented in the two databases of tissue gene expression ([Expression atlas](http://www.ebi.ac.uk/gxa/home) and [Human Protein Atlas](http://www.proteinatlas.org/)) is also possible. The **Custom** button opens a box that allows introducing a list of genes expressed in the user-defined condition. 

![image](images/Tissues-custom-img.png)

# Running the study

Once the VCF file has been input, pathways and tissue of interest have been selected and the conditions under which a variant is deleterious have been defined, the analysis can be carried out. To do so, you can give a name to the job and click on the **Launch Job** button in the bottom of the page. Once the job is launched, the jobs windows is open on the right side of the program.

![image](images/Jobs1-img.png)

In it, the job appears initially in running state. When the job is finished and the results are available, the job appears in the finished status with a check symbol (see below)

![image](images/Jobs2-img.png)

Then, the results can be displayed by clicking on the job.

## The menu options

![image](images/Menu-img.png)

From the menu, using the option **Jobs**, the Jobs window can be acceded any time. The option **Studies** allows accessing the **STUDIES** workspace. The **Profile** option allows changing user's parameters (not useful in anonymous mode). Finally, the option **Logout** ends the session. If the session was in anonymous mode, all the data uploaded and the results obtained are lost. 

# Results

Once the job has finished, which usually take several minutes, the results are available for their visualization. Clicking over the job brings the results screen, where the pathways selected are represented (one pathway per tab) as shown below:

![image](images/results-img1.png)

In the example, the upper sub-pathway of the Calcium signalling pathway is active (blue background) and transmit the signal (black edges). All the genes are expressed and non mutated. The inhibitor _PRKACA_ inhibits _PLN_ that, in consequence, does not inhibits _ATP2A1_. Below, several proteins are not expressed (_TRPC1_, _CACNA1C_) and consequently do not transmit the signal (grey edge). Other genes (_CHRNA7_, _BST1_) are active (blue background) and transmit the signal (black edge) but, unfortunately, the receptor protein (_RYR1_) is neither active (grey background) nor functional (red outline), due to deleterious mutations. In other cases, the signal reaches proteins that are expressed (blue background) but non functional (red outline), such as the case of _ITPR1_. Finally, there are cases for which no information on the expression in the selected tissue is available (yellow background), e.g. _PLCZ1_. In some cases switching the source of expression information (Expression Atlas or Human Protein Atlas) can help. 

Below is a legend for the default colours for edges, outlines and background.

![Legend](images/pathivar-legend.png)

Also, for each pathway a list of the sub-pathways which have changed, with information on the receptor and effector protein, the status and the functionality affected, is reported. This list can be downloaded.

![image](images/result-table-img.png)

***

## Session types

## Anonymous session

By default sessions are started in **anonymous** mode. This means that once the session is finished, either because you log out or after 24 hours of inactivity, all the data uploaded and all the results obtained are lost.

## Registered user session

Additionally, users can create an user account (through the **sign up** option in the initial menu) and login (through the **Login** option) with an user name and a password. In this case, the data and the results are maintained in the account created.