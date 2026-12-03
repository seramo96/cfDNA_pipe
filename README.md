# cfDNA_pipe

Snakemake pipeline for paired-end Illumina cell-free DNA (cfDNA) data from
single-stranded library preparation (SSP). It trims and aligns reads, then builds
fragment-level BED files and fragment-length distributions for fragment length
and position analysis.

## Steps
1. **Find inputs**: locates each sample's paired FASTQs (`*_1.fq.gz`, `*_2.fq.gz`)
   in `DATA`, and stops with an error if none or more than one file matches.
2. **Trim (Cutadapt, two passes)**: removes Illumina adapter sequences, then
   shortens reads to 130 bp to catch any remaining adapter and discards pairs in
   which both reads are shorter than 35 bp.
3. **Align (Bowtie2)**: local alignment (`--very-sensitive-local`) to the genome
   set in `config.yaml`, keeping only concordant pairs with fragments of 10 to 500 bp.
4. **Process alignments (samtools, bedtools)**: name-sorts, keeps properly paired
   reads, and converts them to BEDPE.
5. **Build fragment BED (Perl)**: chromosome, start, end, and fragment length.
6. **Fragment-length distributions (awk)**: raw counts and normalized fractions.
7. **Unique fragments (Perl)**: compresses the BED and keeps unique fragments.

## Configuration (`config.yaml`)
- `DATA`: directory with input FASTQ files
- `RESULTS`: output directory
- `SAMPLES`: sample names
- `SCRIPTS`: directory with the Perl helper scripts
- `GENOME`: one Bowtie2 index for all samples, or one per sample (in sample order)

## Outputs (per sample, in `RESULTS/{sample}/`)
- `{sample}_R1_trim2.fastq.gz`, `{sample}_R2_trim2.fastq.gz`: trimmed reads
- `{sample}.bam`: name-sorted alignments
- `{sample}_pe.bed.gz`: fragments (chromosome, start, end, length)
- `{sample}_uniq_pe.bed.gz`: unique fragments
- `{sample}_braw.len`, `{sample}_bnorm.len`: raw and normalized fragment-length distributions

## Usage
1. Clone the repository and update the full paths in `config.yaml`.
2. Submit the launcher script to an LSF cluster: `bsub < run.sh`
   Snakemake submits each step as its own LSF job through DRMAA (up to 24 at a time),
   using the threads and memory set in each rule, with per-job logs in `logs/`.

## Requirements
Linux, an LSF cluster with DRMAA, Snakemake (version 7 or earlier, since `--drmaa`
was removed in Snakemake 8), Cutadapt, Bowtie2, samtools, bedtools, Perl

## Credits
Snakemake workflow, rules, and shell steps by Stephanie Eramo and Ramachandran Lab, CU Anschutz
`bedpe2bed.pl` and `uniq_STDOUT.pl` written by Srinivas Ramachandran
