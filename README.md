# Project: Zea mays SNP Calling Pipeline

## Directory Structure
- `data/seqs/`: Raw sequencing FASTQ files (Read-only)
- `scripts/`: Bash, Python, and R analysis scripts
- `analysis/`: Intermediate and final output files
- `doc/`: Project notes and manuscript drafts

## Sequencing Files
All raw FASTQ sequences are in `data/seqs/`:

`$ find data/seqs -name "*.fastq"`

- data/seqs/zmaysA_R1.fastq
- data/seqs/zmaysA_R2.fastq
- data/seqs/zmaysB_R1.fastq
- data/seqs/zmaysB_R2.fastq
- data/seqs/zmaysC_R1.fastq
- data/seqs/zmaysC_R2.fastq

## Quality Control Steps
After the sequencing data was received, our first stage of analysis
was to ensure the sequences were high quality. We ran each of the
three lines' two paired-end FASTQ files through a quality diagnostic
and control pipeline. Our planned pipeline is:
1. Create base quality diagnostic graphs.
2. Check reads for adapter sequences.
3. Trim adapter sequences.
4. Trim poor quality bases.
Recommended trimming programs:
- Trimmomatic
- Scythe
TODO: ask sequencing center about adapters
