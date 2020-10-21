## Contaminant Removal Databases

Examples of common non-biological contaminant found in virome data:

1. Fasta file with any amplification primers. (ex. [primerB](https://github.com/shandley/hecatomb/blob/master/databases/contaminants/primerB.fa))
2. Fasta file with library adapter sequences (ex. [NebNext Adapters](https://github.com/shandley/hecatomb/blob/master/databases/contaminants/nebnext_adapters.fa))
3. Fasta file with reverse complement of primerB and adapter truncation (ex. [PrimerB + 6](https://github.com/shandley/hecatomb/blob/master/databases/contaminants/rc_primerB_ad6.fa))
4. Fasta file of vector contaminants (ex. [Vector Contaminants](https://github.com/shandley/hecatomb/blob/master/databases/contaminants/vector_contaminats.fa.gz). Note this is a zipped Fasta file)

## Virus+ Masked Host Reference Genomes

Host reference genomes masked of viral and other (see: http://seqanswers.com/forums/showthread.php?t=42552) sequences.

1. [Human Masked Reference Genome](https://zenodo.org/record/4116107#.X5B7ti9h3UI)
2. [Mouse Masked Reference Genome](https://zenodo.org/record/4116249#.X5CG7y9h3UI)