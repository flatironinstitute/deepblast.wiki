Here, we will provide guidance on how to perform structured queries against protein sequence datasets.  We will first show how to pull down prebuilt databases, and how to build your own queries.

To get started first download the TM-Vec CATH model and the prebuilt database
```
wget https://users.flatironinstitute.org/thamamsy/public_www/tm_vec_cath_model.ckpt
wget https://users.flatironinstitute.org/thamamsy/public_www/tm_vec_cath_model_params.json
wget https://users.flatironinstitute.org/thamamsy/public_www/cath_large.npy
wget https://users.flatironinstitute.org/thamamsy/public_www/cath_large_metadata.npy
wget https://users.flatironinstitute.org/thamamsy/public_www/embeddings_cath_s100_final.npy
wget https://users.flatironinstitute.org/thamamsy/public_www/cath-domain-seqs-large.fa
wget https://users.flatironinstitute.org/thamamsy/public_www/cath-domain-seqs-large.fai
wget https://users.flatironinstitute.org/jmorton/public_www/deepblast-public-data/checkpoints/deepblast-l8.ckpt
```

To search against the `embeddings_cath_s100_final.npy` database, you just need to provide the proteins you want to query in the form a of fasta formatted file.  Say that you have a file called `my_proteins.fasta` that you want to query against the database.  You can perform this query using the following command

```bash
tmvec-search \
    --input-fasta my_proteins.fasta \
    --tm-vec-model tm_vec_cath_model.ckpt \
    --tm-vec-config-path tm_vec_cath_model_params.json \
    --database cath_large.npy \
    --metadata cath_large_metadata.npy \
    --deepblast-model deepblast-l8.ckpt \
    --output hits.txt
```

This will output a table of top K-nearest neighbors for each query protein, in addition to their TM-scores.

# Formatting options

There are three different formats that TM-vec can output, (1) a tabular format, (2) an embedding format and  (3) an alignment format.
Generating the tabular format was demonstrated above. The embedding format takes the input query sequences and converts them to protein vectors. The alignment format computes structural alignments amongst the top K nearest neighbors using DeepBLAST.  If computing alignments, you will need to specify additional files in order to retrieve the original protein sequences (namely the fasta file and the fasta index file).  Specifying alignments can be done as follows

```
tmvec-search \
    --query bagel.fa \
    --tm-vec-model tm_vec_cath_model.ckpt \
    --tm-vec-config tm_vec_cath_model_params.json \
    --database cath_large.npy \
    --metadata cath_large_metadata.npy \
    --database-fasta bagel.fa \
    --database-faidx bagel.fai \
    --deepblast-model deepblast-l8.ckpt \
    --output-format alignment \
    --output alignments.txt
```

In order to specify to output embeddings, just tack on the `--output-embeddings` option and specify the file name.  This will save the embeddings for each protein into an npy file.
Opening numpy files will require the [numpy.load](https://numpy.org/doc/stable/reference/generated/numpy.load.html) function.

# Other things to consider
If you want to run these operations on a GPU, make sure to specify the `--device` flag (i.e. ` --device 'gpu'`). Also keep in mind that performing alignments is extremely resource intensive (i.e. 7 seconds for a pair of 300 aa sequences), so if you just want to identify remotely homologous proteins, you may want to avoid the alignment format. 