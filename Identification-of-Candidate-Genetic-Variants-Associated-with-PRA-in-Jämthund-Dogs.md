Welcome to the JMT-PRA- wiki!

Identifying the genetic cause of autosomal recessive inherited retinal degeneration in Swedish Elkhound (Jämthund) using whole-genome sequencing.

## About
 
This repository documents a 10 hp research training project in bioinformatics. The aim is to gain practical experience in whole-genome sequencing analysis and candidate variant filtering.

## Data
 
Illumina short-read sequencing data from 108 dogs of various breeds, including:
 
- Two Swedish Elkhound trios
- One additional affected Swedish Elkhound
- One unrelated unaffected Swedish Elkhound

## Workflow
 
1. Read quality control
2. Alignment to a canine reference genome (BWA-MEM2)
3. Per-sample variant calling (GATK)
4. Joint genotyping (GATK)
5. Variant-by-sample genotype matrix
6. Candidate variant filtering (assuming all three affected dogs share the same recessive variant)
7. Supervised candidate review and read inspection

## Tools
 
- BWA-MEM2
- GATK
- HPC cluster

## Timeline
| Period | Activities |
|---|---|
| 2–13 November | Introduction, HPC setup, literature reading, quality control and testing scripts |
| 16–27 November | Alignment and per-sample variant calling for all dogs |
| 30 November–11 December | Joint genotyping, genotype matrix generation and candidate filtering |
| 14–18 December | Supervised candidate review, read inspection and final documentation |
| 17 January | Report completion and short oral presentation |


## Status
 
In progress.

## Repository structure
 
```
├── scripts/     # Pipeline scripts
├── results/     # Output tables and candidate variants
├── docs/        # Literature notes and meeting notes
└── README.md