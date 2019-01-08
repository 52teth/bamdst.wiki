# # **bam文件测序深度统计-bamdst**

## 下载并安装：下载安装包并解压后，
1. `git clone https://github.com/shiquan/bamdst.git`
1. `cd bamdst/`
1. `make`
## 软件用法：
1. `bamdst --help`
1. `USAGE : bamdst [OPTION] -p <probe.bed> -o <output_dir> [in1.bam [in2.bam ... ]]`
1. `or : bamdst [OPTION] -p <probe.bed> -o <output_dir> -`
### 区域文件和输出目录是必要的，并且需要注意bed的格式，字段与字段之间一定是制表符，几个空格是不对的！

### example/文件示例：
**有一个bed区域文件和bam文件：MT-RNR1.bed, test.bam**

### 安装好后，需要准备.bed文件及.bam文件，以软件提供的MT-RNR1.bed和test.bam为例：
`./bamdst-master/bamdst -p ./bamdst-master/example/MT-RNR1.bed -o ./test ./bamdst-master/example/test.bam`
###结果输出：
* -coverage.report
* -cumu.plot
* -insert.plot
* -chromosome.report
* -region.tsv.gz
* -depth.tsv.gz
* -uncover.bed
### 其中coverage.report提供的信息很多，具体可参照如下：

1. [Total] Raw Reads (All reads) // All reads in the bam file(s).
1.  [Total] QC Fail reads // Reads number failed QC, this flag is marked by other software,like bwa. See flag in the bam structure.
1.  [Total] Raw Data(Mb) // Total reads data in the bam file(s).
1. [Total] Paired Reads // Paired reads numbers.
1. [Total] Mapped Reads // Mapped reads numbers.
1. [Total] Fraction of Mapped Reads // Ratio of mapped reads against raw reads.
1. [Total] Mapped Data(Mb) // Mapped data in the bam file(s).
1. [Total] Fraction of Mapped Data(Mb) // Ratio of mapped data against raw data.
1. [Total] Properly paired // Paired reads with properly insert size. See bam format protocol for details.
1. [Total] Fraction of Properly paired // Ratio of properly paired reads against mapped reads
1. [Total] Read and mate paired // Read (read1) and mate read (read2) paired.
1. [Total] Fraction of Read and mate paired // Ratio of read and mate paired against mapped reads
1. [Total] Singletons // Read mapped but mate read unmapped, and vice versa.
1. [Total] Read and mate map to diff chr // Read and mate read mapped to different chromosome, usually because mapping error and structure variants.
1. [Total] Read1 // First reads in mate paired sequencing
1. [Total] Read2 // Mate reads
1. [Total] Read1(rmdup) // First reads after remove duplications.
1. [Total] Read2(rmdup) // Mate reads after remove duplications.
1. [Total] forward strand reads // Number of forward strand reads.
1. [Total] backward strand reads // Number of backward strand reads.
1. [Total] PCR duplicate reads // PCR duplications.
1. [Total] Fraction of PCR duplicate reads // Ratio of PCR duplications.
1. [Total] Map quality cutoff value // Cutoff map quality score, this value can be set by -q. default is 20, because some variants caller like GATK only consider high quality reads.
1. [Total] MapQuality above cutoff reads // Number of reads with higher or equal quality score than cutoff value.
1. [Total] Fraction of MapQ reads in all reads // Ratio of reads with higher or equal Q score against raw reads.
1. [Total] Fraction of MapQ reads in mapped reads // Ratio of reads with higher or equal Q score against mapped reads.
1. [Target] Target Reads // Number of reads covered target region (specified by bed file).
1. [Target] Fraction of Target Reads in all reads // Ratio of target reads against raw reads.
1. [Target] Fraction of Target Reads in mapped reads // Ratio of target reads against mapped reads.
1. [Target] Target Data(Mb) // Total bases covered target region. If a read covered target region partly, only the covered bases will be counted.
1. [Target] Target Data Rmdup(Mb) // Total bases covered target region after remove PCR duplications.
1. [Target] Fraction of Target Data in all data // Ratio of target bases against raw bases.
1. [Target] Fraction of Target Data in mapped data // Ratio of target bases against mapped bases.
1. [Target] Len of region // The length of target regions.
1. [Target] Average depth // Average depth of target regions. Calculated by "target bases / length of regions".
1. [Target] Average depth(rmdup) // Average depth of target regions after remove PCR duplications.
1. [Target] Coverage (>0x) // Ratio of bases with depth greater than 0x in target regions, which also means the ratio of covered regions in target regions.
1. [Target] Coverage (>=4x) // Ratio of bases with depth greater than or equal to 4x in target regions.
1. [Target] Coverage (>=10x) // Ratio of bases with depth greater than or equal to 10x in target regions.
1. [Target] Coverage (>=30x) // Ratio of bases with depth greater than or equal to 30x in target regions.
1. [Target] Coverage (>=100x) // Ratio of bases with depth greater than or equal to 100x in target regions.
1. [Target] Coverage (>=Nx) // This is addtional line for user self-defined cutoff value, see --cutoffdepth
1. [Target] Target Region Count // Number of target regions. In normal practise,it is the total number of exomes.
1. [Target] Region covered > 0x // The number of these regions with average depth greater than 0x.
1. [Target] Fraction Region covered > 0x // Ratio of these regions with average depth greater than 0x.
1. [Target] Fraction Region covered >= 4x // Ratio of these regions with average depth greater than or equal to 4x.
1. [Target] Fraction Region covered >= 10x // Ratio of these regions with average depth greater than or equal to 10x.
1. [Target] Fraction Region covered >= 30x // Ratio of these regions with average depth greater than or equal to 30x.
1. [Target] Fraction Region covered >= 100x // Ratio of these regions with average depth greater than or equal to 100x.
1. [flank] flank size // The flank size will be count. 200 bp in default. Oligos could also capture the nearby regions of target regions.
1. [flank] Len of region (not include target region) // The length of flank regions (target regions will not be count).
1. [flank] Average depth // Average depth of flank regions.
1. [flank] flank Reads // The total number of reads covered the flank regions. Note: some reads covered the edge of target regions, will be count in flank regions also.
1. [flank] Fraction of flank Reads in all reads // Ratio of reads covered in flank regions against raw reads.
1. [flank] Fraction of flank Reads in mapped reads // Ration of reads covered in flank regions against mapped reads.
1. [flank] flank Data(Mb) // Total bases in the flank regions.
1. [flank] Fraction of flank Data in all data // Ratio of total bases in the flank regions against raw data.
1. [flank] Fraction of flank Data in mapped data // Ratio of total bases in the flank regions against mapped data.
1. [flank] Coverage (>0x) // Ratio of flank bases with depth greater than 0x.
1. [flank] Coverage (>=4x) // Ratio of flank bases with depth greater than or equal to 4x.
1. [flank] Coverage (>=10x) // Ratio of flank bases with depth greater than or equal to 10x.
1. [flank] Coverage (>=30x) // Ratio of flank bases with depth greater than or equal to 30x.

***

