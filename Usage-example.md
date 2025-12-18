Here is a usage example for utilizing GOGetter to get gene-GO mapping in *Helianthus annuus* with a slurm workload manager. 

Things before starting:

- clone repo
- fasta file of transcripts from species of interest
    - `ha412_transcript_b3.fasta`
- python env configured 
    - `environment.yml` in this repo contains the dependencies that I ran this analysis with. 
- Databases downloaded from TAIR
    - BLAST database
        - Path on TAIR site: `/Home/Download/Proteins/Araport11_protein_lists/Araport_pep_20250411_representative_gene_model`
        - I downloaded this on 12-17-2025, but it was last updated on 04-11-2025 (i.e. date in name)
    - GOSlim database/mapping file
        - Path on TAIR site: `/Home/Download/GO_and_PO_Annotations/ATH_GO_GOSLIM.txt`
        - I downloaded this on 12-17-2025, but it was last updated on 12-01-2025

Then can run `run_gg.sh` which will run BLAST, `parse_best_hits.py` and `make_tables.py`
- `sbatch run_gg.sh /path/to/directory/with/databases/`

**Note**: depending on how your transcripts are named in the original input fasta file, line 65 of `make_tables.py` may have to change to parse the geneID:
* `best_hits_subset['Query'] = best_hits_subset['Query'].str.extract(r'([^\::]+)')`
* ex. my transcripts are named like: `g1.t1::Ha412HOChr01:186-5412` and so that line of code parses them to just be `g1.t1` 
    * if you don't want the gene name parsed, you can just comment this line out. I wanted to cleanup the names in mine. 

The output from this will be:
- `ha412_transcript_b3.fasta.blast` which is the blast run
- `ha412_transcript_b3.fasta.blast.besthits.tsv` which are the best hits from the blast run (output of `parse_best_hits.py`) 
- `ha412_transcript_b3.fasta.blast.besthits.tsv.genes_to_GO_terms.tsv` which is the GO mapping file I wrote code to generate (output of `make_tables.py`)
    - The output can be renamed to whatever works
- Four frequency count .tsv files from original GO getter output (see README for their documentation) (output of `make_tables.py`)

At this point, the mapping file of geneIDs to GO terms is created `ha412_transcript_b3.fasta.blast.besthits.tsv.genes_to_GO_terms.tsv`, but you can continue running GOGetter with `merge_and_viz.py` (see README for their documentation) if desired. 
