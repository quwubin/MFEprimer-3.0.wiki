# MFEprimer 3.0: PCR Primer Quality Control

## Introduction
The name "MFEprimer" comes from the title of the first paper (2009, Bioinformatics): Multiple Factor Evaluation 
of the specificity of PCR primers. And both the version 1.0 and version 2.0 (2012, NAR) are only focused on primer
specificty, leaving dimers and hairpins for users. However, dimers and hairpins are very important factors 
affecting success of PCR. So, for version 3.0, we expand the functions of MFEprimer, and make it as a 
full-functional primer quality control (PrimerQC, maybe the new name) program.

## Features of v3.0
1. genomewide specificity check. Allowed mismatch at the 3' end, but exclude the first base at the 3' end. This feature will make MFEprimer more sensitively and accurately, the price is slow.
2. new and fast dimer check algorithm;
3. new and fast hairpin check algorithm;
4. primers compatible check for multiplex PCR;
5. thermodynamics based hybridization analysis;
6. core algorithm was rewritten with golang, which is fast and parallel.

## TODO
1. Adjust parameters more sensitively for hairpins and dimers.
2. Update the thermodynamics calculation for hairpins and dimers.

## Notes
1. Register an account to help you manage your tasks, you won't miss or forget any tasks any more.
    ![Manage tasks](https://github.com/quwubin/image/raw/master/MFEprimer/mfeprimer_3_task_management.png)
2. Because of the highly similar of the 16S sequences, MFEprimer may report errors when checking quality of primers against 16S databases (e.g., Bacteria 16S, Fungal 28S and Archaea 16S).

## Support
1. [iGeneTech Bioscience Co., Ltd.](www.igenetech.com)
2. [Xiaolei Wang](mailto:xlwang@bmi.ac.cn) & [Dr. Dongsheng Zhao](mailto:dszhao@bmi.ac.cn)
