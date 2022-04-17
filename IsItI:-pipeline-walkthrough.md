# Introduction

This is a walkthrough on how to run our `Is I It?` pipeline. For this, we will be using the test data available in [here](https://github.com/danielsarj/is-it-i-project/tree/main/test_data). It's expected that the user will provide one or multiple sample FASTQ files (single or paired ends), as well as one or multiple reference genomes (provided as FASTA files or Accession Numbers). After the pipeline finishes running, results will be located inside a `IsItI_results` folder. 

Those are the arguments accepted:

* `-h`, `--help`: show all possible arguments accepted and exit
* `-s SINGLE`, `--single SINGLE`: name of single-end fastq.gz file
* `-p1 PAIR1`, `--pair1 PAIR1`: name of first paired-end fastq.gz file
* `-p2 PAIR2`, `--pair2 PAIR2`: name of second paired-end fastq.gz file
* `-ts TXTS`, `--txts TXTS`: name of text file with fastq.gz files
* `-r REFERENCE`, `--reference REFERENCE`: name of reference fasta file
* `-tr TXTR`, `--txtr TXTR`: name of text file with reference fasta files
* `-a ACCESSION`, `--accession ACCESSION`: reference NCBI accession code
* `-ta TXTA`, `--txta TXTA`: name of text file with reference NCBI accession codes

# Running the pipeline

## Running the Docker Image

First, make sure you have the latest Docker image. It can be found in our [Docker Hub Repository](https://hub.docker.com/r/danielsarj/isiti). Alternatively, you can make sure you have the latest version by running:

```
docker pull danielsarj/isiti
```

If it's your first time downloading the image, or if you have an older version, you will get the latest version. But, if you already have the latest version, a message will appear on your screen that indicates that the image is up to date. 

Then, run the image in a detached container using the following command:

```
docker run -it -d --name isiti danielsarj/isiti
```

To make sure that the container is running in the background, use the command `docker ps`. It will list all containers running at the moment, and you should be able to see the `danielsarj/isiti` image running under the name of `isiti` and its Container ID. 

## Preparing input files

For our demonstration, we will be covering the scenario in which multiple FASTQ files and multiple reference Accession Numbers are given as this example covers a broad application of our tool, and few changes are needed if running under other scenarios. First, we will make sure to have our input files in the correct format. 

The first input consists of a text file with the names of our FASTQ input files, one file name per line. As one set of our FASTQ files are paired samples, file names should be on the same line in the text file, separated by a space character. The file should look like this:

```
ERP110720.fastq.gz
SRR6519218_subset_1.fastq.gz SRR6519218_subset_2.fastq.gz
```

As for the text file containing our references, the file will contain accession codes, one per line. The file should look like this:

```
NC_001538
NC_001699
```

## Running IsItI 

Now that the container is running, and input files are ready, you will need to copy all your input files to the Docker container that is running with the `docker cp` command. In our case, those are the commands used:

```
docker cp ERP110720.fastq.gz isiti:/
docker cp SRR6519218_subset_1.fastq.gz isiti:/
docker cp SRR6519218_subset_2.fastq.gz isiti:/
docker cp accession_files.txt isiti:/
docker cp fastq_files.txt isiti:/
docker cp IsItI_main.py isiti:/
```

Alongside the input files, make sure to copy the `IsItI_main.py` script into the Docker container as well (as shown above). 

Now that all files are in there, we can attach to the container.

```
docker attach isiti
```

After attaching to the container, we simply run the `IsItI_main.py` script as we normally would do. In our example scenario, this is our command line:

```
python3 IsItI_main.py -ta accession_files.txt -ts fastq_files.txt
```

Once the pipeline finishes running, we can detach from the container by pressing `CTRL-p` followed by `CTRL-q`. Make sure to properly detach from the container, as exiting the container will cause it to end (the results are still in there!). Once detached, we can copy the folder with the pipeline results into our local machine with the following command:

``` 
docker cp isiti:/IsItI_results/ .
``` 

Now that we have successfully ran the pipeline and copied the final results into our local machine, we can stop running the container. Use the command:

```
docker stop isiti
```

## Reading results files

The `IsItI_results/` folder will contain one folder (`fastqc_reports/`) and two files (`IsItI_results.csv` and `IsItI.log`).

* `fastqc_reports/`: this folder contains the FastQC quality reports, conducted before (ends with `fastqc.html`) and after (ends with `out_fastqc.html`) the quality trimming step in the pipeline. 
* `IsItI.log`: this file contains records of steps done throughout the pipeline, such as quality assessment, quality filtering, and sample-to-reference mapping in order to help the user troubleshoot any problems if necessary. 
* `IsItI_results.csv`: this is a comma-separated values file with the following columns: `Sample`, `Reference`, `Reads in Sample`, `Reads Mapped to Reference`, and `Average Coverage (reads/nt)`. In this file, each line corresponds to a sample-reference pair, as noted by the first two columns. The third and fourth columns, `Reads in Sample` and `Reads Mapped to Reference`, contain the total number of reads post-QC in the sample file and the number of reads that mapped to the reference genome, respectively. Lastly, the `Average Coverage (reads/nt)` column contains an estimated average coverage in reads per nucleotide in the reference. Important: this is *not* the same as the ratio of mapped reads by reference length, as reads cover multiple nucleotides at a time. In our example scenario, this is how the output looks like:

```
Sample,Reference,Reads in Sample,Reads Mapped to Reference,Average Coverage (reads/nt)
ERP110720,NC_001538,641960,1,0.007762468464971861
ERP110720,NC_001699,641960,0,0
SRR6519218_subset_1,NC_001538,397666,50,1.05103823015719
SRR6519218_subset_1,NC_001699,397666,2671,90.26900584795321
```