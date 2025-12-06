# Enzyme-Digestion-Step-by-Step-Pipeline
Python pipeline for in-silico proteomics: finds ORFs from a bacterial genome, digests proteins with multiple enzymes, calculates peptide m/z values, and performs ion-statistics to identify which protease gives the most unique, informative peptides for MS analysis.
Pipeline Overview

This project consists of four standalone Python scripts that work together:

Task 1 – ORF Finder
Extracts protein-coding open reading frames from a bacterial genome FASTA file.
Supports all six reading frames, stop-codon detection, ambiguous nucleotides, and ORF length filtering.

Task 2 – Protein Digester
Simulates in-silico proteolysis using Trypsin, Lys-C, Arg-C, or Glu-C.
Implements biological cleavage rules, Proline inhibition, and up to one missed cleavage.
Outputs FASTA-formatted peptides for downstream mass-spec analysis.

Task 3 – Mass Analyzer
Calculates monoisotopic or average peptide masses and converts them to m/z values (+1 charge).
Incorporates water mass and proton addition to replicate real MS ionisation.

Task 4 – Ion Statistics Calculator
Quantifies peptide frequencies across m/z ranges, supports fixed bins or sliding windows, and identifies unique diagnostic ions for protein identification efficiency.

Goal of the Pipeline

Determine which protease (Trypsin, Lys-C, Arg-C, or Glu-C) provides the highest likelihood of unambiguous protein identification using peptides in the 1000–1500 m/z range with +1 charge and up to 1 missed cleavage.

Features
	•	Fully command-line controlled (argparse)
	•	No user interaction required
	•	No external dependencies (pure Python)
	•	Compatible with Unix/CoCalc environments
	•	Writes clean, pipeline-ready outputs between stages
	•	Optimised for reproducibility and scientific interpretation

Bioinformatics Context

This workflow mirrors real proteomics pipelines: genome translation → protease digestion → peptide m/z computation → ion statistics evaluation.
It allows comparison of proteases to identify which enzyme yields the most unique, informative peptides for mass spectrometry identification.
