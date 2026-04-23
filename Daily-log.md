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

23/4 - Tried running my job for STAR once more, but it took a long time for just sample 1 (control 1), so therefore I chose to terminate and cancel that job. I also read on the BRAKER3 git, that hisat2 is more compatible compared to STAR (which was a bit discouraged to use). So I wrote two scripts for hisat2, one for indexing and one for mapping, submitted them both and they were both completed within roughly two hours. I got the right bam files and started writing the script for BRAKER3 but will continue tomorrow. I also added a section in my wiki for RepeatMasker. 