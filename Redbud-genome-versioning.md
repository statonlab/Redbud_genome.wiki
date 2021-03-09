## Version 1.0 genome
* Redbud draft assembly sent by Dr. Amanda Hulse-Kemp. Raw pacbio long reads. Created using falcon and falcon-unzip.
* Base directory - `/pickett/projects/redbud/analyses/version_1`  
* Primary contig file - `/pickett/projects/redbud/analyses/version_1/1_falcon_unzip/redbud_v1.0.0.fasta`

## Version 2.0 genome
* Found chloroplast contamination in version 1.0 assembly. Mapped pacbio long reads to redbud chloroplast genome. Filtered out reads which mapped 90% or more. Redid assembly using filtered reads with Canu.
* Base directory - `/pickett/projects/redbud/analyses/version_2`