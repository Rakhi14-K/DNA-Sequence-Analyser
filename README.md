
# DNA Sequence Analysis Tool

This repository contains a Python-based bioinformatics tool for analyzing DNA sequences in FASTA format.

## Features
- **FASTA Parsing:** Efficiently loads multiple sequences into Python dictionaries.
- **ORF Detection:** Identifies Open Reading Frames across multiple reading frames and calculates their lengths.
- **k-mer Counting:** Implements a sliding window algorithm to find the most frequent 12-mers across a dataset.

## Dataset
The analysis was performed on `dna2.fasta`, which contains 18 genomic sequences.

## Key Findings
- **Longest ORF:** 2394 base pairs.
- **Max 12-mer Frequency:** 10 occurrences.
