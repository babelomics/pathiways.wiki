Pathivar documentation

# Input Data file

## Uploading VCF file from your local desktop

## Selecting sample from a multi-sample VCF

## Inheritance pattern
Recessive inheritance means both genes in a pair must be defective to cause the phenotype (typically disease). People with only one defective gene in the pair are considered carriers. Dominant inheritance means that the phenotype arises with only one defective gene. 
When both alleles of a gene harbor mutations, but the mutations are different, these mutations are called compound heterozygous. PATHiVar allows considering this type of effect.

## Prediction of the impact of the mutation
Typically, stop loss, stop gain and splicing disrupting variants are considered damaging mutations. The impact and damaging effect of non-synonymous variants on the functionality of the affected protein can be predicted by computing SIFT ([Kumar et al 2009](http://www.nature.com/nprot/journal/v4/n7/abs/nprot.2009.86.html)) and Polyphen ([Ramentsky et al., 2002](http://nar.oxfordjournals.org/content/30/17/3894.short)) damage scores. This prediction can be extended outside the coding regions using the phastCons ([Siepel et al., 2005](http://genome.cshlp.org/content/15/8/1034.short)) conservation score. By default, variants with a phastCons conservation score higher than 200, a SIFT score lower than 0.05 or a Polyphen score higher than 0.95 are considered as damaging. The threshold value can be changed by the user
 
# Results

![Legend](images/pathivar-legend.png)