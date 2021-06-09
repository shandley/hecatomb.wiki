# Primers and Adapter Considerations

Rigorous primer and adapter removal is critical for virome analysis. Diligent removal of primers and adapters help prevent false-positive taxonomic assingment to sequences in reference databases that may not have been properly quality controlled to remove common adapters and primers, and assembly may suffer by building kmer graphs based around common primer/adapter sequences instead of biological sequence. Primer and adapter removal is relatively fast, so there is no reason to not be rigorous in contaminant removal.

# Hecatomb Default Primers and Adapters
The primers and other contaminant files in the hecatomb /contaminants directory are relevant to the primer-adapter sequences used in the Handley lab when they use their [RdA/B protocol] (https://github.com/shandley/hecatomb/blob/contaminant_removal_update/docs/RdAB_detailed_protocol.pdf). In order to amplify DNA and RNA viruses a set of primers is used which we refer to as primerB. PrimerB is a set of 24 16-base balanced PCR primers.

In addition, we typically use the [NEBNext DNA library kits] (https://www.neb.com/nebnext-ultra-ii-fns-dna/nebnext-ultra-ii-for-dna-library-prep?gclid=EAIaIQobChMIg7GQyfeK8QIVf21vBB3FjAcbEAAYASABEgLclvD_BwE) instead of TruSeq. We have found this to be much more cost effective than the TruSeq kits. 

If your lab follows the [RdA/B protocol] (https://github.com/shandley/hecatomb/blob/contaminant_removal_update/docs/RdAB_detailed_protocol.pdf) used in our lab then everything will work perfectly. However, if you use your own primer set you will need to make the following modifications.

Alternatively, if you do not have primers in your protocol you can just run it as is. The primer removal steps will still run, but nothing will happen since the primers in the contaminant folder should not exist in your samples, and it only takes a few seconds per file to run.

