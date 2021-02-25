
## Journal Entry #1 - Initial Setup
 * Setup student repo
   * Create course journal
 * Install Docker
    * Create a new image and container from the bcb420 Dockerfile, by running this command:
    
          docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2021


## Journal Entry #2 - Course Prep & Refresher
### Basic Prep
<b>1.1 Plagiarism</b>: This course adopts a **Full Disclosure Policy**, which means that the contents in this course are fully disclosed. This encourages us to enhance our problem-solving skills by seeking out approaches people have taken and being familiar with the research already available on this topic. This process must be a) transparent and b) compiling is no substitution for understanding course material. Use APA citation for this course. Never adjust the results. 
<br>

<b>Task 4</b>
Visit the following sites and read carefully
* Smart Strategies (OSAI)
* How Not to Plagiarize (UofT Writing Advice) 
* Quoting (UofT Writing Advice)
* Paraphrasing and Summarizing (UofT Writing Advice)
* Standard Documentation formats (UofT Writing Advice)<br>

<em>Then - for your own reference - put a model of the following three types of references into your journal:</em>
1. procedure in the methods section of a journal article, as you would cite it in a technical report;
2. piece of code you found in a StackOverflow article, as you would put it as a comment into computer code;
3. contents from a classmate’s journal that you incorporate into your own journal.



## Journal Entry #3 Expression Analysis
• Microarray and RNAseq methods to estimate mRNA expression levels in the cell.<br>
• Microarray experiments have largely been replaced by RNASeq <br>
    • quantification of transcribed mRNA by high-throughput sequencing and mapping reads to genes.<br>
• After sequencing samples and controls of fragmented mRNA, reads are then aligned to the reference genome. <br>
• However, in order to convert reads to counts, we need to determine the nature of the experiment. (TopHat, STAR, HISTAT)<br>
• The first step is to align them to the genome and identify the gene from which they came from. <br>
• Aligned reads are stored in SAM (or BAM) files, which contain annotations such as chromosome name, start, and end.<br>
• After alignment, reads are converted to counts in FPKM or RPKM - which account for library normalization

## Journal Entry #4 NCBI GEO Gene Expression database
• The transcriptome is the set of a cell's mRNA molecules that originated from the genome -mostly <br>
• RNA that is transcribed from the genome is not yet fit for translation but must be processed.

## Journal Entry #5 Discovering Differentially Expressed Genes
### Differential Expression
- "A gene is differentially expressed if an observed difference or change in read counts or expression levels between two experimental conditions is statistically significant. To identify differentially expressed genes between two conditions, it is important to find the statistical distributional property of the data to approximate the nature of differential genes" [PMID: 26949988](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4827276/) <br>
• Heatmaps identifies the individual genes and show how they are up-and down-regulated in the individual experiments of the data set.

## Journal Entry #6 GEO2R

### Task: Analyze data set with GEO2R<br>
- From youtube video: Tutorial on analyzing microarray data to retrieve a list of differentially expressed genes <br>
- Define groups: T0, T1, T2, ... T5. <br>
- Value distribution button: Calculates the distributions of the expression values for each sample and displays the data as a box plot.
- Look for differentially expressed genes <br>
- "Significant differential expression is mathematically determined for genes that have **low variance within groups and large differences between groups**"



