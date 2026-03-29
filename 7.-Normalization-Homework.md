## Task Information

**Objective:** Complete the normalization assignment    
**Time estimated:** 45 mins     
**Time taken:** 30 mins  
**Date started:** 2026-01-27    
**Date completed:** 2026-01-27    

## Progress

#### 1. Pulled the bookdown repo into my student repo as a subtree
* In terminal, used <code>git remote add external_exercise3 https://github.com/bcb420-2026/Exercise_data_normalization.git</code> then <code>git subtree add --prefix=in_class_exercises/normalization external_exercise3 main --squash</code>
* Then, launched RStudio from docker
* Set working directory to "projects" (the book won't knit unless the working directory is the book's)
* Used <code>bookdown::render_book(".")</code> to render book  
    * Originally, had an error rendering due to a typo in chapter 3  
    * Fixed typo (spelling of "tidyverse"), which fixed error  

#### 2. Working through book  
* Chapter 1 defines normalization as the process of removing unwanted technical variation between samples while maintaining a biological signal  
    * Notes that for sequencing data, you need to consider both technology (sequencng depth, gene length) and the amount of RNA, the signal you are actually after  
    * Also, since normalization is one of the first analysis steps, it can significantly affect downstream results   
* Chapter 2 expands on the difference between technological and biological variation  
    * Technological: different sequencing depths/ library sizes, batch effects, and gene length bias  
    * Biological: condition, treatment, disease status  
* Chapter 3 reccomends that one visualize the state of the raw data before deciding on a normalization method  
    * It provides example code for generating a boxplot and density plot  
    * Also, you can preview a table of some data  
* Chapter 4 details some normalization methods  
    * Library-size scaling: divide each sample by it's total reads, which corrects for sequencing depth. very simple.  
    * Counts-per-million (CPM): type of normalization with many variation. accounts for library size always, PLUS other options. for example, TPM also accounts for gene length. Says TPM is prefered over CPM (unsure by who? always?)  
    * Distribution-based normalization: Includes methods like quantile normalization, forces distributions to match  
    * RNA-seq composition-aware methods: TMM or RLE, both associated with a specific R package. Both try to adjust around the median    
* Chapter 5 is a worked example  
    * No new information over previous chapters, except includes filtering of low count genes  

#### 3. Chapter 6: exercises  
* For exercises 1 and 2, filtering out lowly expressed genes changes the box plot  
* For exercise 3, the "worked example" workflow can be used to process the datasets  


## Conclusion and Outlook
The RNA-seq composition-aware methods seem to be the best for this class' project  




