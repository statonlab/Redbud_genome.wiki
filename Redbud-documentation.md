Welcome to the Redbud_genome wiki!

Working directory `/pickett_flora/projects/redbud`

## 1. Juicer analysis
Juicer is a pipeline to process Hi-C data which are typically used to study chromatin architecture. It transforms raw sequence data into a list of Hi-C contacts which are pairs of genomic positions that were adjacent to each other in 3D space during the experiment.  
Base directory for this analysis: `/pickett_flora/projects/redbud/analyses/1_juicer_20200112`
The commands below were used to run juicer on redbud draft genome in fasta format and HiC data - 
```bash
# make a directory called references
mkdir references
cd references

# copy the redbud genome to this directory
cp ../../../assembly/all_p_ctg.fa .

# load BWA
spack load bwa

# create index files for the genome
bwa index all_p_ctg.fa

# back up one directory and make a new directory called "restriction_sites"
mkdir restriction_sites
cd restriction_sites
python /pickett_flora/software/juicer/misc/generate_site_positions.py DpnII all_p_ctg ../references/all_p_ctg.fa

# The above command outputs a text file with the restriction site information in each contig. Use the following command to generate a chromosome size file
awk 'BEGIN{OFS="\t"}{print $1, $NF}' all_p_ctg_DpnII.txt > all_p_ctg_DpnII.chrom.sizes

# make a new folder with a symbolic link for HiC data in it
mkdir fastq
cd fastq
ln -s ../../../raw_data/* .

# run juicer
nohup bash /pickett_flora/software/juicer/scripts/juicer.sh \
	-g all_p_ctg \
	-D /pickett_flora/software/juicer/ \
	-t 30 \
	-d /pickett_flora/projects/redbud/analyses/1_juicer_20200112/ \
	-z ./references/all_p_ctg.fa \
	-p ./restriction_sites/all_p_ctg_DpnII.chrom.sizes \
	-y ./restriction_sites/all_p_ctg_DpnII.txt &
```

**NOTE** - Juicer took 2 days to run! It ran fine and successfully created the "merged_nodups.txt" file which is to be used by 3d-dna as input file. However, inter.hic and inter_30.hic files were not created because it could not detect Java on my PATH.

**UPDATE** - Since, Juicer didn't run properly the first time, we ran Juicer again, this time making sure that Java is installed and it is in the PATH. The file to be used in further analyses is `/pickett_flora/projects/redbud/analyses/3_juicer_20200116/aligned/merged_nodups.txt`

-----------------------
## 2. 3D-Dna
3D-Dna is a custom computational pipeline to correct misassembles, anchor, order and orient fragments of DNA based on Hi-C data. Base directory for this analysis - `/pickett/projects/redbud/analyses/2_3d-dna_20200115`. Commands used are as follows - 
```bash
# soft link for draft fasta assembly
ln -s ../../assembly/all_p_ctg.fa .

# soft link for merged_nodups file
ln -s ../1_juicer_20200112/aligned/merged_nodups.txt .

# load GNU parallel - very important
spack load parallel

# first, create soft links for draft fasta assembly and merged_nodups file and then run 3d-dna pipeline
nohup bash /pickett_flora/software/3d-dna/run-asm-pipeline.sh --merge all_p_ctg.fa merged_nodups.txt &

# NOTE - it ignored --merge flag because it has not been developed yet :(
```
**NOTE - Got more fragmented output than input contigs**. Follow the [author suggestion](http://www.aidenlab.org/forum.html?place=msg%2F3d-genomics%2F2yxV9gmj-80%2FFFDn4xLlAAAJ) to increase '--editor-repeat-coverage' to 4.

Base directory for this analysis - `/pickett_flora/projects/redbud/analyses/4_3d-dna_20200118`

```bash
cd /pickett_flora/projects/redbud/analyses/4_3ddna_20200118
spack load parellel
nohup bash /pickett_flora/software/3d-dna/run-asm-pipeline.sh --editor-repeat-coverage 4 ../../assembly/all_p_ctg.fa ../3_juicer_20200116/aligned/merged_nodups.txt &
```
**RESULT** - The above parameter did not work. The resulting assembly is even more fragmented than the first round with default parameters.

**NOTE** - We observed that redbud genome file is contaminated with chloroplast reads. We blasted redbud genome file to cp genome and observed
that many contigs had alignment length of more than 10 Kb. So, we decided to go the raw reads stage, map all the raw reads to cp genome, filter out any reads which mapped more than 90% to the cp genome, and generate a new assembly with canu and purge_dups. Filtered reads are present here - 
```
/pickett_flora/projects/redbud/version_2/2.0.0/analysis/1_filter_cp/redbud_clean_PBreads.fasta
```

## 3. Canu assembly
Base directory - `/pickett_flora/projects/redbud/version_2/2.0.0/analysis/2_canu_20210205`  
Commands used - 
```bash
spack load minimap2
/pickett_flora/software/canu-2.1.1/build/bin/canu -p redbud_canu_no_cp -d . genomeSize=367m maxMemory=500g maxThreads=30 -pacbio ../../preads/1_filter_cp/redbud_clean_PBreads.fasta >& out.txt
```
Stats - 
```
The file is redbud_v2.0.0.fasta
The number of contigs is 4683
The total length of the contigs is 601495741
The average length of the contigs is 128442.396113602
The largest contig is 11444105
The smallest contig is 5538
The number of Ns is 0
N50: 250283
L50: 338
N90: 52795
L90: 2977
```

## 4. Purge dups
Base directory - `/pickett_flora/projects/redbud/version_2/2.1.0/analysis/1_purged_canu_20210208`
Commands used - 
```bash
echo "/pickett_flora/projects/redbud/preads/1_filter_cp/*fasta" > pblist.txt

ln -s ../4_canu_run2_20210205/redbud_canu_no_cp_run2.contigs.fasta .

python /home/bkapoor/purge_dups-1.0.1/scripts/pd_config.py redbud_canu_no_cp_run2.contigs.fasta pblist.txt

spack load minimap2
export PATH=$PATH:/pickett_flora/software/busco/bin/

python /home/bkapoor/purge_dups-1.0.1/scripts/run_purge_dups.py config.json /home/bkapoor/purge_dups-1.0.1/bin/ redbud -p bash >& out.txt
```
Stats - 
```
The file is redbud_v2.1.0.fasta
The number of contigs is 803
The total length of the contigs is 316101702
The average length of the contigs is 393650.936488169
The largest contig is 11444105
The smallest contig is 5447
The number of Ns is 8717
N50: 1259476
L50: 66
N90: 184304
L90: 315
```

## 5. Juicer
Base directory - `/pickett_flora/projects/redbud/version_2/2.2.0/analysis/3_juicer_run1_20210208`
```bash
mkdir references
cd references

# copy genome file here
spack load bwa
bwa index redbud_no_cp_canu_run2.purged.fa

mkdir restriction_sites
cd restriction_sites
python /pickett_flora/software/juicer/misc/generate_site_positions.py DpnII redbud_no_cp_canu_run2.purged ../references/redbud_no_cp_run2.purged.fa
awk 'BEGIN{OFS="\t"}{print $1, $NF}' redbud_no_cp_canu_run2.purged_DpnII.txt > redbud_no_cp_canu_run2.purged.chrom.sizes

# make sure to load BWA before running this
nohup bash /pickett_flora/software/juicer/scripts/juicer.sh \
	-g redbud_canu_no_cp_run2.purged \
	-D /pickett_flora/software/juicer/ \
	-t 30 \
	-d /pickett_flora/projects/redbud/analyses_canu_purged_no_cp/3_juicer_run1_20210208/ \
	-z ./references/redbud_canu_no_cp_run2.purged.fa \
	-p ./restriction_sites/redbud_canu_no_cp_run2.purged_DpnII.txt \
	-y ./restriction_sites/redbud_canu_no_cp_run2.purged.chrom.sizes &
```

## 6. 3d-dna
The main challenge for us was to properly implement 3d-dna pipeline. Because for muscadine and redbud we were getting more fragmented assembly than the input one. So, after consulting forums many times and trying different parameters, these are the commands that gave us the best result.  
Base directory - `/pickett_flora/projects/redbud/version_2/2.2.0/analysis/11_3d_dna_run7_20210210`  
Commands used -
```
nohup bash /pickett_flora/software/3d-dna/run-asm-pipeline.sh --editor-repeat-coverage 10 --editor-coarse-resolution 50000 --editor-coarse-region 250000 redbud_canu_no_cp_run2.purged.fa merged_nodups.txt &
```
So, I think the reason why editor-repeat-coverage of 10 worked here because when we load the hic map in JBAT and with coverage 1D track and hover the mouse on it, the maximum value it has is around 9-9.5 and Olga (author of 3d-dna) suggests putting editor-repeat-coverage more than that value.
Assembly file - `redbud_canu_no_cp_run2.purged.FINAL.fasta`  
Assembly stats - 
```
The number of contigs is 494
The total length of the contigs is 316414773
The average length of the contigs is 640515.734817814
The largest contig is 52567638
The smallest contig is 1000
The number of Ns is 321788
N50: 40703182
L50: 4
N90: 33779695
L90: 7
```  
busco stats - 
```
C:98.4%[S:96.5%,D:1.9%],F:1.1%,M:0.5%,n:1614	  
	1587	Complete BUSCOs (C)			  
	1557	Complete and single-copy BUSCOs (S)	  
	30	Complete and duplicated BUSCOs (D)	  
	18	Fragmented BUSCOs (F)			  
	9	Missing BUSCOs (M)			  
	1614	Total BUSCO groups searched
```
busco stats for the 7 longest pseudomolecules - 
```
C:98.2%[S:96.3%,D:1.9%],F:1.1%,M:0.7%,n:1614	  
	1585	Complete BUSCOs (C)			  
	1555	Complete and single-copy BUSCOs (S)	  
	30	Complete and duplicated BUSCOs (D)	  
	18	Fragmented BUSCOs (F)			  
	11	Missing BUSCOs (M)			  
	1614	Total BUSCO groups searched
```
Pretty good! So this is our near complete primary redbud genome assembly. Cheers!

## 7. RepeatModeler
Base directory for this analysis - `/pickett_flora/projects/redbud/version_2/2.2.0/analysis/20_repeatmodeler_run1_20210226`  
Commands used -
```
# install repeat modeler
conda install -c bioconda repeatmodeler

# build database
BuildDatabase -name redbud_v1.0 -engine ncbi redbud_v1.0.fasta

# run repeat modeler
RepeatModeler -pa 8 -database redbud_v1.0 >& repeatmodeler.log &
```

## 8. RepeatMasker
This pipeline was used to soft mask the genome which means that the sequences of repeat families were converted to lower case nucleotides.  
Base directory - `/pickett_flora/projects/redbud/version_2/2.2.0/analysis/21_repeatmasker_run1_20210227`  
Commands used - 
```
# soft link for the repeat sequences from repeat modeler
ln -s ../1_repeatmodeler_run1_20210226/redbud_v1.0-repeat-families.fa .

# soft link redbud genome file
ln -s ../../analyses_canu_purged_primary/11_3d_dna_run7_20210210/redbud_v1.0.fasta .

# run repeat masker
nohup RepeatMasker -lib redbud_v1.0-repeat-families.fa -pa 20 -nolow -xsmall -gff redbud_v1.0.fasta -dir /pickett/projects/redbud/analyses_v1.0/2_repeatmasker_run1_20210227/ &

# process repeats
ProcessRepeats -species eudicotyledons redbud_v1.0.fasta.cat.gz 
```

Soft-masked genome file - `/pickett_flora/projects/redbud/version_2/2.2.0/analysis/21_repeatmasker_run1_20210227/redbud_v2.2.0_softmasked.fasta`
