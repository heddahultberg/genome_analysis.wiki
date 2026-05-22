On this page I will document all the progress during the project.

**8/4** - Github workshop where I set up my repository, started navigating GitHub and linked the repository to my local computer and UPPMAX. I also started on my project plan 

**9/4** - Continued working on the project plan

**10/4** - Finished the project plan and submitted the link to the github wiki page

**14/4** - Started on the structure of the repo and added folders according to project plan. Located paths for soft links.

**15/4** - Continued to structure repo and started quality control as well as trimming of illumina short reads with FastQC and Trimmomatic. Quality control was also done on the long reads from Nanopore. Unfortunately, I could not run my Trimmomatic script as the job was held of by admin.

**16/4** - Tried running my Trimmomatic script the entire morning but was always "cancelled". Turns out that the allocated resources for our project has run out and my script will not be run. Completed my script for the assembly with Flye, so when I can run my script, that is ready. I will keep updating my wiki and add as much as I can. Also, in the meantime I will go through some of the theory and how some of the softwares work, which paramters they need etc. UPDATE: both my jobs for Trimmomatic and Flye could be run. Trimmomatic was completed in roughly 30 minutes time, and the results from FastQC came back a bit improved than the initial QC. The job for Flye was left to run and I did continous check-ups to ensure there weren't any errors.

**17/4** - The initial genome assembly was completed (using Flye) and took less time than expected. I checked on the output and started analyzing the results. I kept working on my results page for the pre-processing and also wrote the script for polishing. I ran the script for alignment (using BWA) and started my job for polishing with Pilon.

**19/4** - Polishing was completed on 17/4. Finished off my pre-processing page on wiki and made scripts for QUAST and BUSCO, ran both of them and made a script for RepeatMasker. Began writing down the results for the genome-asssembly on wiki

**21/4** - Ran RepeatMasker and wrote script for STAR (RNA-mapping), submitted the batch-job as well. Hopefully the allocated time will be enough otherwise I might need to fix it tomorrow. I started on the script for BRAKER3 and my plan is to run both annotations, i.e. structural (BRAKER3) and functional (eggNOG) before the end of the week. 

**22/4** - Finished my wiki for genome assembly and evaluation.

**23/4** - Tried running my job for STAR once more, but it took a long time for just sample 1 (control 1), so therefore I chose to terminate and cancel that job. I also read on the BRAKER3 git, that hisat2 is more compatible compared to STAR (which was a bit discouraged to use). So I wrote two scripts for hisat2, one for indexing and one for mapping, submitted them both and they were both completed within roughly two hours. I got the right bam files and started writing the script for BRAKER3 but will continue tomorrow. I also added a section in my wiki for RepeatMasker. 

**24/4** - Finished and sumbitted my job for BRAKER3 and also started on my script for eggNOG-mapper. 

**25/4** - THe job for BRAKER3 was finished and the brakes.aa output was used as one of the inputs for eggNOG-mapper. The job for the functional annotation was then submitted, but the job struggled a bit to take off due to some wrong flags. The biggest problem was when I tried using the flag choosing HMM, as suggested in the student manual, but this was not supported by eggNOG and in the end I used  `--data_dir /sw/data/eggNOG/5.0.0/rackham/`, mentioned in the github for eggNOG-mapper. I also added my results into the wiki, on RNA-mapping and structural annotation.

**26/4** - eggNOG-mapper had completed the functional annotation and I started writing down the results on my wiki. I also started writing on my script for the differential expression analysis (i.e. scripts for read counting and then expression analysis). 

**8/5** - Submitted my FeatureCounts job earlier this week and analysed the results, plus added them in my wiki. Will clean up the wiki during the weekend and submit the job for DESeq2. My goal is to have every mandatory process done until monday (11/5) and then start with the further analyses. If I feel like I do not have enough time I will maybe remove one of the extra analyses. Right now I can't access UPPMAX, and there is no indication on when it will begin to work again.

**10/5** - Uppmax began working again and I submitted my job for DESeq2, obtained the results and added more of my functional annotation (eggnog-results) to my wiki. 

**11/5** - Started writing down my results for the DE analysis and began making plots to show my results. 

**12/5** - Continued with my results section.

**13/5** - Contiued with interpreting my results for the DE analysis and added a new wiki page for the higher grade questions. Some of the answers are already somewhat present on other pages but just to clarify I added the new page. 

**14/5** - Wrote more about the results. 

**15/5** - Started to revise my wiki and added more detailed explanations related back to the questions for grade 4, woven into the already existing text (as I saw I had already started to answer a lot of them).

**16/5** - Continued on the same thing and will do the further analyses tomorrow. 

**17/5** - Finished script for merqury and sent away. Started looking at the question connected to the analyses step and started writing about them on the wiki page. Plan to maybe do the synteny analysis instead of GO enrichment.

**18/5** - Looked at the results from merqury, not completely sure if it was a succesful run or not, so will ask TA tomorrow just to be sure. Read through the entire wiki and what I have written down so far. Will clean up the wiki before wednesday and finish my power-point for the presentation. 

**19/5** - Worked on wiki

**20/5** - Worked on wiki and started on presentation. Also though of starting another further analysis but dropped this (again).

**21/5** - Added more onto wiki and made good progress on summarizing my results. 

**22/5** - Added the last bits onto the wiki, was persuaded by my TA to do GO enrichment as my second analysis but then had to let that go as well, feeling a bit overwhelmed and wanting to focus on presenting what I have actually found instead. The presentation started to come together. 



