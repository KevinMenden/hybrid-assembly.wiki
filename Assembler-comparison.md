# Comparison of hybrid-assemblers
While this pipeline was written, the performance of the different implemented assembly tools was evaluated 
on different datasets. This was mainly done with a low- to medium-coverage scenario in mind (8-10x Nanopore, 20-40x Illumina), but will be extended for other scenarios as well.

The choice which assembler to use depends also on the type of genome to be analyzed. Some tools might perform better on microbial genomes while others will perform better on large eukaryotic genomes.

All statistics were calculated using QUAST. The assemblies were created using the tools from this pipeline.

## Low to medium coverage
The following assemblies were made during the test-phase of the pipeline, because we wanted to now which assembler would perform best with the following coverages:
* Short-reads: 20-40x
* Long-reads: 5-10x

Because it was planned to assemble the genomes of multiple samples from several species (mammals, human), it was not feasible to create larger coverages. For this test, only Nanopore long-reads were used. Data from different species was downloaded and subsampled to 10x long-reads and 25x short-reads.

#### E. coli K-12

|Metric | MaSuRCA | SPAdes | Canu |
|-------|---------|:-------:|-----|
|N50    |test     |         |     |
|N50    |test     |         |     |
|N50    |test     |         |     |
|N50    |test     |         |     |
|N50    |test     |         |     |
|Runtime|  |   |
|Memory | | |

#### Candida

#### C. elegans





