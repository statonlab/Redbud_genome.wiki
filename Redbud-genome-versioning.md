## Version 1.0 genome
* Redbud draft assembly sent by Dr. Amanda Hulse-Kemp. Raw pacbio long reads. Created using falcon and falcon-unzip.
* Base directory - `/pickett_flora/projects/redbud/analyses/version_1`  
* Primary contig file - `/pickett_flora/projects/redbud/analyses/version_1/1_falcon_unzip/redbud_v1.0.0.fasta`

## Version 2.0 genome
* Found chloroplast contamination in version 1.0 assembly. Mapped pacbio long reads to redbud chloroplast genome. Filtered out reads which mapped 90% or more. Redid assembly using filtered reads with Canu.
* Base directory - `/pickett_flora/projects/redbud/analyses/version_2`
* Primary conitg file - `/pickett_flora/projects/redbud/analyses/version_2/2.0.0/1_canu_20210205/redbud_v2.0.0.fasta`

### Version 2.1.0 genome
* Removed haplotypic duplications with purge_dups
* Base directory - `/pickett_flora/projects/redbud/analyses/version_2`
* Primary contig file - `/pickett_flora/projects/redbud/version_2/2.1.0/final_files/redbud_v2.1.0.fasta`

### Version 2.2.0 genome
* Juicer and scaffolding with HiC
* Base directory - `/pickett_flora/projects/redbud/analyses/version_2`
* Pseudo-chromosome level redbud genome file - `/pickett_flora/projects/redbud/version_2/2.2.0/final_files/redbud_v2.2.0.fasta`
