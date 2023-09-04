Welcome to the Pipeline_for_eDNA_with_Nanopore wiki!

This first wiki is to introduce how to run the excellent Kraken 2 classifier on Nanopore data (in fastq).

## How to load the Kraken2 software (from pre-installed conda environment):

```
module load apps/anaconda3/5.2.0/bin
```

```
conda env list
```

```
conda activate kraken2
```

activate module located in igfs folder:

```
/pathstomyconda_environments/conda-envs/kraken2
```

---

# How to load the Bracken software (from pre-installed conda environment):

```
conda activate bracken
```

activate module located in igfs folder:

```
/pathstomyconda_environments/conda-envs/bracken
```

# Build my own custom-database in Kraken2:

This is how I built a COI database from COI genbank sequences which I pre-downloaded before.

Make a directory where the future database will be:

```
mkdir /path_to_database/db_folder
```

Copy the fasta files for the sequences into this folder.

## Load sequences downloaded from genbank. 
Also note, in all subsequent commands, `--threads 10` is set to allow 10 cores to the command. Make sure you have those resources available, otherwise, modify the number of cores to the ones available to you.

```
kraken2-build --add-to-library /path_to_fasta_file/COI_sequences.fasta --db /path_to_database/db_folder --threads 10
```

In this similar way, you can also add your own generated sequences that may not be in genbank. There are a couple of steps that need to be followed (basically to make sure it looks like the sequences from genbank). 

```
kraken2-build --add-to-library /path_to_fasta_file/my_COI_sequences.fasta --db /path_to_database/db_folder --threads 10
```

This will all keep adding to the database, it won't overwrite it. When we are happy we have all the sequences, we can proceed to build.

## Option 1: 
Build database from all sequences downloaded from Genbank. Note: Although this is the optimal way, this option is very very hard to complete when having hundreds/thousands of sequences with large sequence length variation. After allowing for sufficient memory and time, the program got stuck for me. I had over 600,000 sequences and even after clustering these by similarity and re-running a smaller subset of 400,000, it still had problems completing. It's a common problem, there have been many discussions about this in forums.

```
kraken2-build --build --db /path_to_database/db_folder --threads 10
```

## Option 2: 
Fast build. Build database from subsample of sequences. Note: This option completed very quickly, but downside is it only does it on a subsample of sequences, so some samples may be absent from final database. Use this if the first option doesn't work.

```
kraken2-build --build --db /path_to_database/db_folder --fast-build --threads 10
```

Finally, build the Bracken database.

We need to deactivate the current Kraken2 environment and activate the bracken environment. To leave an enviroment, use this command:

```
conda deactivate
```

And then `conda activate bracken` to load the bracken environment.

Build the bracken database:

```
bracken-build -d path_to_database/db_folder -t 10 -k 35 -l 200
```

where `-t` is the number of core processors, `-k` is the k-mer size, `-l` is the average size of your reads. 

Aside: To get the average size of your read files, you can run the following script:

```
sh calculate_lengths_fastq.sh
```

Note: This is the kmer size suggested for Kraken2 users. If you used Kraken1, you have to set this to number to 31.

Now database is ready and available, we can proceed to classify the samples!

---

# Classify samples:

To keep things organised, make a directory that will have all the input data (or data to analyse).

```
mkdir Samples_to_analyse/
```

Copy or move all the input data (data to analyse) in it.
In my case, since I'm dealing with Nanopore data, I kept the structure in which they come out of the sequencer, but combined all the "pass" reads into 1 fastq file for each barcode.

Make sure you are in the Kraken2 environment. Instructions how to deactivate and activate this module are above.

To make sure everything is tidy, I usually direct the results to a separate folder inside the working directory. In this example I called it `results_files`.

```
mkdir kraken2_results
```

## Commands for classifying reads in Kraken2

The general structure of the kracken 2 command for classifying reads is:

```
kraken2 --db path_to_database/db_folder --threads 6 --classified-out path_to_results/Sample_classif.txt --report path_to_results/Sample.k2report --output path_to_results/Sample.kraken2 Sample_Input_file.fastq"
```

Here is an example of a script that will generate the Kraken2 commands for the data (which follows the Nanopore structure). This may not work if you have the data files arranged in a different way. If you have loads of memory available, you can just execute the commands for Kraken2. Otherwise, you can just submit these as a job in the server. This will write all output files in the result folder created in the steps above.

```
sh generate_kraken_commands_Nanopore.sh
```

If you want to execute straight away, you can do:

```
generate_kraken_commands_Nanopore.sh
```

I chose to redirect these to a submission script.


---

# Bracken 
Re-estimation of abundance and preparing data for visualisation.

First inside the "kraken2_results" folder, I create a new one where all my bracken outputs will go:

```
cd ./kraken2_results/
mkdir bracken_results
```

Using my prebuilt Bracken database (which I set specifically for my read sizes), I ran bracken with the following general command:

```
bracken -d path_to_database/db_folder -i sample.k2report -r 200 -l S -t 10 -o kraken2_results/bracken_results/sample.bracken -w kraken2_results/bracken_results/sample.breport
```

In my case, as I was dealing with multiple samples (which are now in 1 single folder), I ran the following script:

```
sh generate_bracken_commands.sh
```

This generates the same bracken commands for each of my result files as input and output. Finally, I run the following script to generate Krona plots:

```
sh make_krona_plots.sh
```

The way this script is designed, is better to copy the script and place it in the folder where all the bracken outputs are. 
This script will run across all my bracken outputs in that folder and uses the scripts in [[Kraken_tools|https://github.com/jenniferlu717/KrakenTools/]] toolkit available in github.

To generate the visualisation in Pavian, if you have not downloaded/installed it in R, you can run the interactive version online (which only admits 7 reports at a time):

https://fbreitwieser.shinyapps.io/pavian/

You will need to upload the ".breport" files (which contain the abundance re-estimation).


For more information and other options, you can follow the excellent [[paper|https://www.nature.com/articles/s41596-022-00738-y#Sec31]] by the Kraken2/bracken authors.
