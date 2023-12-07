# Step 1: Downloading the assembled files from ncbi BioProject
The assembled genome have been downloaded from DDBJ/ENA/GenBank under BioProject [PRJNA433283](https://www.ncbi.nlm.nih.gov/bioproject/?term=PRJNA433283) in `.fna format`
### Output
```
 ├──  ncbi_dataset
    ├── GCF_003000935.1
      ── GCF_003000935.1_ASM300093v1_genomic.fna
    ├── GCF_003000855.1
      ── GCF_003000855.1_ASM300085v1_genomic.fna
    ├── GCF_003001075.1
      ── GCF_003001075.1_ASM300107v1_genomic.fna
    ├── GCF_003000835.1
      ── GCF_003000835.1_ASM300083v1_genomic.fna
    ├── GCF_003001055.1
      ── GCF_003001055.1_ASM300105v1_genomic.fna
    ├── GCF_003000775.1
      ── GCF_003000775.1_ASM300077v1_genomic.fna
    ├── GCF_003001025.1
      ── GCF_003001025.1_ASM300102v1_genomic.fna
    ├── GCF_003000815.1
      ── GCF_003000815.1_ASM300081v1_genomic.fna
    ├── GCF_003000945.1
      ── GCF_003000945.1_ASM300094v1_genomic.fna
    ├── GCF_003001155.1
      ── GCF_003001155.1_ASM300115v1_genomic.fna
    ├── GCF_003000975.1
      ── GCF_003000975.1_ASM300097v1_genomic.fna
    ├── GCF_003001125.1
      ── GCF_003001125.1_ASM300112v1_genomic.fna
    ├── GCF_003001115.1
      ── GCF_003001115.1_ASM300111v1_genomic.fna
    ├── GCF_003001085.1
      ── GCF_003001085.1_ASM300108v1_genomic.fna
    ├── GCF_003000865.1
      ── GCF_003000865.1_ASM300086v1_genomic.fna
    ├── GCF_003000915.1
      ── GCF_003000915.1_ASM300091v1_genomic.fna
    ├── GCF_003064065.1
      ── GCF_003064065.1_ASM306406v1_genomic.fna
    ├── GCF_003000895.1
      ── GCF_003000895.1_ASM300089v1_genomic.fna
```

# Step 2: Strain typing
Strain typing refers to the process of characterizing or identifying different strains of a particular organism, such as bacteria, viruses, or fungi. It involves analyzing genetic, biochemical, or other specific features to differentiate between various subtypes or variants within a species.
In microbiology, strain typing is crucial for understanding microbes' diversity and behaviour, especially concerning infectious diseases. The aim of this project is to reproduce the strain typing data analysis of _**Eschericia coli**_ genomes. The bacteria were isolated from wastewater treatment plants in Taizhou, China.

  ### Script for moving all fna files from different directories to the same directory
```
#!/bin/bash
#Authors: Oumarou Soro and Mike Mugo
#Date: 18/11/2023
#Date of last modification: 05/12/2023
#Usage: bash moving_files.sh
cd ./
#Creating a new directory
mkdir mini_project
#Moving files
cd GCF_003000775.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003000815.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003000835.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003000855.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003000865.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003000895.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003000915.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003000935.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003000945.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003000975.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003000995.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003001015.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003001025.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003001055.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003001075.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003001085.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003001115.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003001125.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003001155.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
cd -
cd GCF_003064065.1
cp *.fna /home/soro/Assignment/ncbi_dataset/mini_project
echo "Done"
```
  ### mlst Script
The analysis was performed using the command line mlst 2.23.0.
```  
#!/bin/bash
#Authors: Oumarou Soro and Mike Mugo
#Date: 18/11/2023
#Date of last modification: 05/12/2023
#Usage: bash mlst.sh  
for i in *.fna
do
mlst $i -q | cut -f1, 2, 3 >> E_coli_Sequence_Types.tsv
echo "Mlst performed successfully!"
done

```
### Output
To open the mlst results file named E_coli_Sequence_Types.tsv, used the following command
```
cat E_coli_Sequence_Types.tsv
```

| File name | Bacteria name | Sequence Types (STs) |
|:- |:- |:- |
| GCF_003000775.1_ASM300077v1_genomic.fna | ecoli_achtman_4 | 88 |
| GCF_003000815.1_ASM300081v1_genomic.fna | ecoli_achtman_4 | 1722 |
| GCF_003000835.1_ASM300083v1_genomic.fna | ecoli_achtman_4 | 155 |
| GCF_003000855.1_ASM300085v1_genomic.fna | ecoli_achtman_4 | 405 |
| GCF_003000865.1_ASM300086v1_genomic.fna | ecoli_achtman_4 | 38 |
| GCF_003000895.1_ASM300089v1_genomic.fna | ecoli_achtman_4 | 155 |
| GCF_003000915.1_ASM300091v1_genomic.fna | ecoli_achtman_4 | 167 |
| GCF_003000935.1_ASM300093v1_genomic.fna | ecoli_achtman_4 | 1193 | 
| GCF_003000945.1_ASM300094v1_genomic.fna | ecoli_achtman_4 | 155 |
| GCF_003000975.1_ASM300097v1_genomic.fna | ecoli_achtman_4 | 405 |
| GCF_003001025.1_ASM300102v1_genomic.fna | ecoli_achtman_4 | 744 |
| GCF_003001055.1_ASM300105v1_genomic.fna | ecoli_achtman_4 | 405 |
| GCF_003001075.1_ASM300107v1_genomic.fna | ecoli_achtman_4 | 1193 |
| GCF_003001085.1_ASM300108v1_genomic.fna | ecoli_achtman_4 | 405 |
| GCF_003001115.1_ASM300111v1_genomic.fna | ecoli_achtman_4 | 167 |
| GCF_003001125.1_ASM300112v1_genomic.fna | ecoli_achtman_4 | 450 |
| GCF_003001155.1_ASM300115v1_genomic.fna | ecoli_achtman_4 | 155 |
| GCF_003064065.1_ASM306406v1_genomic.fna | ecoli_achtman_4 | 405 |

   ### Interpretation
 The Sequence typing generated eight different STs. The strains that classified to ST405 and ST155 were accounted for 55.56% (n = 10). The STs represented by two strains were ST1193 (n = 2) and ST167 (n = 2). The remaining strains (n = 4) were singletons and represented their own ST.
###### Note:
These results are identical to those of the authers findings.

  # Step 3: AMR, virulence genes, and plasmids screening
AMR stands for antimicrobial resistance, a significant global health concern. It refers to the ability of microorganisms (such as bacteria, viruses, parasites, and fungi) to resist the effects of medications designed to kill them or inhibit their growth.
When microbes become resistant to antimicrobial drugs, infections become more difficult to treat, leading to prolonged illness, increased healthcare costs, and higher mortality rates. Overuse and misuse of antimicrobial drugs in both humans and animals, as well as poor infection prevention and control practices, contribute to the development of antimicrobial resistance.
To address this issue, a multidisciplinary approach is required, involving healthcare professionals, policymakers, researchers, veterinarians, and the general public. Strategies to combat AMR include:

1. Promoting appropriate use of antimicrobials: ensuring these drugs are prescribed and used only when necessary, at the right doses, and for the correct duration.

2. Enhancing infection prevention and control: Implementing measures to prevent the spread of infections in healthcare settings, communities, and agriculture

3. Investing in research and development: developing new antimicrobial drugs, diagnostic tools, and alternative treatments to combat resistant infections.

4. Surveillance and monitoring: tracking the spread of resistant microbes and identifying emerging resistance patterns.

5. Education and awareness: educating healthcare professionals, patients, and the public about the importance of using antimicrobials responsibly and understanding the implications of antimicrobial resistance.
   #### Script for AMR screening using abricate 1.0.1
```
 #!/bin/bash
#Authors: Oumarou Soro and Mike Mugo
#Date: 18/11/2023
#Date of last modification: 05/12/2023
#Usage: bash AMR_screening.sh
#Go to the current directory
    cd ./
#Screening for AMR, Virulence genes, and Plasmids`
  abricate --db plasmidfinder --csv *.fna > plasmids_results.csv
  abricate --db vfdb --csv *.fna > virulence_results.csv
  abricate *.fna --csv > AMR_results.csv
#After the ARG screening
echo "ARG screening was done successfully!"

```
### Output
#### AMR genes

|STs|Beta-lactam|Aminoglycosides|sulfonamides|Tetracycline|MLS B|Fluoroquinolne|Fosfomycin|Phenicol|Trimetroprime|Bleomycin| Colistin|
|:- |:- |:- |:- |:- |:- |:- |:-|:- |:- |:- |:- |
| 88 | blaEC-13, blaCTX-M-14 |aadA2, aadA1, aac(3)-IVa, aph(4)-Ia,aph(3')-Ia |sul2, sul3|tet(B) | | |fosA3 |cmlA1, floR |dfrA12 | | |
|1722| blaEC-19, blaCTX-M-27 | | | | | | | | | | |
| 155|blaEC-18, blaCTX-M-14 | | | | | | | | | | |
| 405 |blaCTX-M-15, blaEC-8 |aph(6)-Id, aph(3'')-Ib | sul2|tet(A) | | | |floR  | | | |
|38 |blaEC-8, blaCTX-M-14 | aadA5, aac(3)-IId |sul1 | |mph(A) | | | | | dfrA17| | |
| 155 | blaEC-18, blaCTX-M-14 | | | | | | | | | | |
| 167 |blaEC-15, blaCTX-M-15, blaCTX-M-27 |aadA5, aac(3)-IIe |sul1 | tet(B)|mph(A), erm(B) | | | |dfrA17| | |
| 1193 |blaEC-5, blaTEM-1, blaCTX-M-14 | aph(3'')-Ib, aph(6)-Id, aac(6')-Ib-AKT, aac(3)-IId | sul2| tet(A)| | | | cmlA1| | | |
| 155 | blaEC-18, blaCTX-M-14 | | | | | | | | | | 
| 405 |blaCTX-M-15, blaEC-8 | aph(6)-Id, aph(3'')-Ib | sul2| tet(A)| | | | floR| | | |
| 744 | blaEC, blaNDM-5, blaTEM-1, blaCTX-M-14 |rmtB1, aph(6)-Id, aph(3'')-Ib, aph(3')-IIa, aac(3)-IVa |sul2 |tet(B) |mph(A) |oqxB, oqxA | fosA3 |floR |dfrA17|ble-MBL, bleO |mcr-1.1| 
| 405 |blaCTX-M-15, blaEC-8 | aph(6)-Id, aph(3'')-Ib, | sul2|tet(A) | | | |floR | | | |
| 1193 | blaCTX-M-14, blaEC-5 | | | | | | | | | | |
| 405| blaCTX-M-15, blaEC-8, blaCTX-M-27 |aph(6)-Id, aph(3'')-Ib |sul2 |tet(A) | | | |floR | | | |
| 167 | blaEC-15, blaCTX-M-15 |aadA5, aac(3)-IIe |sul1 |tet(B) |mph(A), erm(B) | | | |dfrA17| | |
| 405 |blaEC-15, blaCTX-M-27 |aadA5, aph(3'')-Ib, aph(6)-Id |sul1, sul2 |tet(A) |mph(A) | | | |dfrA17| | |
| 155 |blaEC-18, blaCTX-M-14 | | | | | | | | | | |
| 405 | blaEC-8, blaCTX-M-15 |aph(6)-Id, aph(3'')-Ib  |sul1 |tet(A) | | | |floR | | | |

[AMR Results of the authers](https://www.frontiersin.org/files/Articles/455467/fmicb-10-01797-HTML/image_m/fmicb-10-01797-t002.jpg)


# Virulence genes

|STs|Beta-lactam|Aminoglycosides|sulfonamides|Tetracycline|MLS B|Fluoroquinolne|Fosfomycin|Phenicol|Trimetroprime|colistin|
|:- |:- |:- |:- |:- |:- |:- |:-|:- |:- |:- |
| 88 |  | | | | | | | | | |
|1722| | | | | | | | | | |
| 155| | | | | | | | | | |
| 405 | | | | | | | | | | |
|38 | | | | | | | | | | | |  
| 155 | |  | | | | | | |  | | 
| 167 | | | | | | | | |  | | 
| 1193 |  |  | | | | | | |  | | 
| 155 |  |  | | | | | | |  | | 
| 405 | |  | | | | | | |  | | 
| 744 |  |  | | | | | | |  | | 
| 405 |  |  | | | | | | |  | | 
| 1193 |  |  | | | | | | |  | | 
| 405|  | | | | | | | |  | | 
| 167 | | | | | | | | |  | | 
| 405 |  | | | | | | | |  | | 
| 155 |  |  | | | | | | |  | | 
| 405 |  |  | | | | | | |  | | 

# Plasmids

|STs|Beta-lactam|Aminoglycosides|sulfonamides|Tetracycline|MLS B|Fluoroquinolne|Fosfomycin|Phenicol|Trimetroprime|colistin|
|:- |:- |:- |:- |:- |:- |:- |:-|:- |:- |:- |
| 88 |  | | | | | | | | | |
|1722| | | | | | | | | | |
| 155| | | | | | | | | | |
| 405 | | | | | | | | | | |
|38 | | | | | | | | | | | |  
| 155 | |  | | | | | | |  | | 
| 167 | | | | | | | | |  | | 
| 1193 |  |  | | | | | | |  | | 
| 155 |  |  | | | | | | |  | | 
| 405 | |  | | | | | | |  | | 
| 744 |  |  | | | | | | |  | | 
| 405 |  |  | | | | | | |  | | 
| 1193 |  |  | | | | | | |  | | 
| 405|  | | | | | | | |  | | 
| 167 | | | | | | | | |  | | 
| 405 |  | | | | | | | |  | | 
| 155 |  |  | | | | | | |  | | 
| 405 |  |  | | | | | | |  | | 




# Step 4: Phylogeny
Phylogeny refers to the evolutionary history and relationships among a group of organisms. A phylogenetic tree shows the evolutionary connections between different species, depicting how they have evolved and diverged from a common ancestor over time. Scientists use various methods, including molecular biology, genetics, morphology, and fossil records, to reconstruct phylogenetic trees and understand the evolutionary relationships among different species. These trees help us comprehend the evolutionary paths, genetic connections, and diversity of life on Earth.
To determine the relatedness between the 18 _E. coli_ strains, we used an online tool called [CSIPhylogeny](https://cge.food.dtu.dk/services/CSIPhylogeny/) that build the tree based on Single Nucleotide Polymorphisms (SNPs). It calls SNPs, filters them, does site validation, and infers a phylogeny based on the concatenated alignment of the high-quality SNPs.
