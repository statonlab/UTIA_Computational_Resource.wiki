This wiki will help orient new users to accessing and using the UTK HPSC ISAAC-NG system.

## Other related wikis

- [[UT‐StorR Wiki]]
- [[ISAAC Globus Collections]]
- [[ISAAC: Helpful Tips]]

## Getting started

1. [Request an account](https://portal.acf.utk.edu/user_requests/new_user/welcome/)
2. Go to the [Submit a HPSC Request](https://utk.teamdynamix.com/TDClient/2277/OIT-Portal/Requests/ServiceDet?ID=45020&_gl=1*2w3neb*_ga*MjUyNjc4NzIyLjE3MjEyMjc2NjE.*_ga_275S8CRNYW*MTcyMjUzMTMyOS40MC4xLjE3MjI1MzE1MTIuMC4wLjA.) link and ask for a new project (this may only be performed by PIs). By default this will produce a 1TB directory in addition to the designated home and scratch directories. If more space is required consider submitting additional help tickets.
3. Request access to the following partitions:
  - **condo-ut-genomics** (QOS: **genomics**)
  - **condo-utia** (QOS: **condo**)

### Fresh installation of miniconda3 to scratch directory

If you're comfortable re-installing miniconda3 from scratch into your scratch directory, here is a way:

First, make sure your SCRATCHDIR variable is set to the new isaac24 location

```bash

# add to your ~/.bashrc
export SCRATCHDIR="/lustre/isaac24/scratch/<you username goes here>"
```

If you have any previous conda init lines in your `~/.bashrc`, remove them. They look like the following:

```
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/lustre/isaac24/scratch/rkuster/miniconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/lustre/isaac24/scratch/rkuster/miniconda3/etc/profile.d/conda.sh" ]; then
        . "/lustre/isaac24/scratch/rkuster/miniconda3/etc/profile.d/conda.sh"
    else
        export PATH="/lustre/isaac24/scratch/rkuster/miniconda3/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<
```

Now install miniconda fresh.

```bash
mkdir -p $SCRATCHDIR/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O $SCRATCHDIR/miniconda3/miniconda.sh
bash $SCRATCHDIR/miniconda3/miniconda.sh -b -u -p $SCRATCHDIR/miniconda3
rm $SCRATCHDIR/miniconda3/miniconda.sh
source $SCRATCHDIR/miniconda3/bin/activate
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
$SCRATCHDIR/miniconda3/bin/conda init
source .bashrc
```

If you want base when you log in, run the following:

```bash
conda config --set auto_activate_base true
source .bashrc
```





---

# Staton Lab UTIA Computational Biology Consulting and Resources

Welcome to the UTIA Computational Biology Consulting and Resources wiki! 


## Computational Equipment

This is user and system administration documentation for our university servers and links to guides and documentation on how to install and run programs.

New to this equipment or wondering what this is all about? Start with the [[FAQs]].

A brief overview of this system can be found in our [orientation slides](https://docs.google.com/presentation/d/1exKbbO2W8mYisBG-3DMbvAZWMk2_ULXD9Org6KGMAsA/edit?usp=sharing); this wiki will go into greater depth on these topics.

Check [this page](https://docs.google.com/spreadsheets/d/1oAzmR4450ycprFHfvqkkwitMKT9G9OIulQuWZ9aweNU/edit?usp=sharing) to make sure you have been approved to use our servers.

[Calendar to book time](https://calendar.google.com/calendar/u/0?cid=M2FuNmIzZTZkc2VnYnF0MnBkZXUzaDdnYjRAZ3JvdXAuY2FsZW5kYXIuZ29vZ2xlLmNvbQ)

## Table of Contents:

### 1. Getting Started

* [Getting Logged In](Getting-Logged-In)

* [UTIA Computational Resource Servers](UTIA-Computational-Resource-Servers)

### 2. Best Practices

* [Calendar - Booking Time for Processes and Server-Usage](Calendar---Booking-Time-for-Processes-and-Server-Usage)

* [Data Storage, Space Management, and Transferring Data](Data-Storage,-Space-Management,-and-Transferring-Data)

  * [Rclone Google Drive Remote Setup](Rclone-Google-Drive-Remote-Setup)

* [Naming Files and Directories](Naming-Files-and-Directories)

* [UTIA-CR Data Usage](https://github.com/statonlab/StatonLabDocs/wiki/UTIA%E2%80%90CR-Data-Usage)

### 3. Package Information

* [Installing New Packages](Installing-New-Packages)

  * [Installing Conda, Setting Up Environments, and Installing Packages](Installing-Conda,-Setting-Up-Environments,-and-Installing-Packages)

  * [Spack Modules - How to Find, Install, and Load](Spack-Modules---How-to-Find,-Install,-and-Load)

* [Installed Program Notes](Installed-Program-Notes)

* [Running Nextflow Pipelines](Running-Nextflow-Pipelines)


## Bioinformatics Assistance
[Bioinformatics Assistance](https://bioinfo.utk.edu) is offered by [Dr. Meg Staton, Associate Professor (EPP)](https://epp.tennessee.edu/people/directory/dr-meg-staton/) and Ryan Kuster, computational genomics analyst.

We welcome questions about **DNA and RNA data analysis** as well as **Linux, R, and python**. Appointments with Meg Staton (Associate Professor, EPP, mstaton1@utk.edu) and/or Ryan (rkuster@utk.edu) can also be made via email. 


## Workshops
We regularly offer workshops on getting started with Linux and RNASeq analysis as well as journal clubs focused on computational biology. Registering to receive course credit is optional; all are welcome.


We appreciate feedback on what other topics would be beneficial to students, postdocs, and faculty.

* [Fall 2024 - EPP 622 Bioinformatics Applications](https://github.com/mestato/EPP622_2024/wiki)
* [January 2024 - Nextflow and Containers Workshop](https://github.com/ryandkuster/NF_workshop/wiki) - 3 day workshop covering the basics of using NextFlow and containers (Docker/Apptainer).
* [August 2023 - RNA-Seq Workshop](https://github.com/statonlab/RNA_workshop) - 5 day workshop covering RNA-Seq essentials, builds directly off of the Command Line Workshop.
* [August 2023 - Command Line Workshop](https://github.com/statonlab/CLI_workshop) - 2 day workshop for absolute beginners to command line.
* [January 2022 - RNASeq analysis](https://github.com/statonlab/EPP_575_RNASeq_Workshop/wiki) - All course materials are available including recordings of sessions. If you would like to be added to the servers and follow along at your own pace, please contact Ryan (rkuster@utk.edu).
* Fall 2021, EPP 604: Journal Club Topic: Genome Evolution. 
* Spring 2020, EPP 604: Journal Club Topic: RNA Sequencing. 
* [Fall 2020 - EPP622 Bioinformatic Applications](https://github.com/mestato/EPP622_2020/wiki) - Full semester course, 3 credit hours, covering intro to Linux, intro to python, DNA sequence analysis for variants, RNASeq analysis for differential gene expression. All course materials are available including recordings of sessions. If you would like to be added to the servers and follow along at your own pace, please contact Meg (mstaton1@utk.edu). *To be offered Fall 2022*
* [Fall 2019 - workshop or EPP 531,  Practicing Python with Rosalind](https://github.com/statonlab/introtopython/wiki) 
* [Summer 2019 - workshop or EPP 531,  Introduction to Python](https://github.com/mestato/PracticingPythonRosalind/wiki)
