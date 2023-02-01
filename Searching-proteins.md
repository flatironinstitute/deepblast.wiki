Here, we will provide guidance on how to perform structured queries against protein sequence datasets.  We will first show how to pull down prebuilt databases, and how to build your own queries.

To get started first download the TM-Vec CATH model and the prebuilt database
```
wget https://users.flatironinstitute.org/thamamsy/public_www/tm_vec_cath_model.ckpt
wget https://users.flatironinstitute.org/thamamsy/public_www/tm_vec_cath_model_params.json
wget https://users.flatironinstitute.org/thamamsy/public_www/embeddings_cath_s100_final.npy
wget https://users.flatironinstitute.org/jmorton/public_www/deepblast-public-data/checkpoints/deepblast-l8.ckpt
```

To search against the `embeddings_cath_s100_final.npy` database, you just need to provide the proteins you want to query in the form a of fasta formatted file.  Say that you have a file called `my_proteins.fasta` that you want to query against the database.  You can perform this query using the following command

```bash
tm_vec_run.py \
    --input-fasta my_proteins.fasta \
    --tm-vec-model tm_vec_cath_model.ckpt \
    --tm-vec-config-path tm_vec_cath_model_params.json \
    --deepblast-model deepblast-l8.ckpt \
    --output output-directory
```


