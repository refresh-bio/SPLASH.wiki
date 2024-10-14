****Part below will also part of the public repo****
***

# Motivation
At its core, SPLASH detects biologically important sequences based on k-mers and statistical methodology. These sequences are usually represented as extenders (anchor+target concatenation) or compactors. Some additional steps are typically required to make biological discoveries. An example of such may be running blast on extenders. SPLASH provides a way to run various post-processing (some of which are default). Each postprocessing is defined in a dedicated JSON file. Its format is described later in this document. 

## Make SPLASH run additional post-processing
To run postprocessing that is not called by SPLASH in the default, one should use parameter `--postprocessing_item <path>`, where `<path>` is the path to a JSON post-processing definition file. This switch may be used multiple times to run many post-processings. They are executed in the order of appearance in the command line. Default post-processings are always run at the beginning, before any defined with `--postprocessing_item` parameter (**should it be that way?**).

## Disable default post-processing
To disable default postprocessing, one may use `--exclude_postprocessing_item <path>`, where `<path>` is the path to a JSON post-processing definition file. For example, to disable blast, one should use `--exclude_postprocessing_item postprocessing/blast.json`. This parameter may appear multiple times to disable many post-processings.

# JSON post-processing definition file format
The JSON post-processing definition file should contain a JSON object with the following fields:
 - `name` [REQUIRED] - the name of postprocessing. It is used to create a post-processing run directory. Assuming SPLASH is run with the default `--outname_prefix,` i.e., `result` and the `name` is `blast` SPLASH will create the directory `result_blast` where the postprocessing will be run,

 - `command` [REQUIRED] - this defines a command that will be run in postprocessing. In this command, one may (and probably will need to) specify placeholders (inside `{}` like in Python format), which will be used by SPLASH to put the path to the input file(s) for post-processing. For example, if the command is `wc -l {significant_extendors_fasta}` SPLASH will first transform TSV file with significant anchors to a FASTA file with extendors, and the path to this file will be passed to a command in place of a placeholder. Supported placeholders are listed [here](#subsection-supported-placeholders),

- `test_run` [OPTIONAL] - if this field is defined SPLASH will, at the initial stage (before running anything time-consuming), run this command, and if it exits with a status different than 0, SPLASH will fail with an appropriate message. This may be useful, for example, to force SPLASH to test if proper software is installed and available on PATH. It is highly recommended to define this field because it may help the user understand that he/she needs to install this software (for example, blast).


## Supported placeholders
Below is the list of supported placeholders that may be used in `command`, assuming `--outname_prefix` of SPLASH run was the default (i.e., `result`):
 - `all_extendors_tsv`- will pass path to `result.after_correction.all_anchors.tsv`,
 - `significant_extendors_tsv`- will pass path to  `result.after_correction.scores.tsv`,
 - `top_target_entropy_extendors_tsv`- will pass path to `result.after_correction.scores.top_target_entropy.tsv`,
 - `top_effect_size_extendors_tsv`- will pass path to `result.after_correction.scores.top_effect_size_bin.tsv`,
 - `compactors_top_target_entropy_tsv` - will pass path to `result_compactors/after_correction.scores.top_target_entropy.tsv`,
 - `compactors_top_effect_size_bin_tsv`- will pass path to `result_compactors/after_correction.scores.top_effect_size_bin.tsv`,

 - `all_extendors_fasta`- the same as `all_extendors_tsv`, but SPLASH will extract extendors from TSV and store them in FASTA format,
 - `significant_extendors_fasta`- the same as `significant_extendors_tsv`, but SPLASH will extract extendors from TSV and store them in FASTA format,
 - `top_target_entropy_extendors_fasta`- the same as `top_target_entropy_extendors_tsv`, but SPLASH will extract extendors from TSV and store them in FASTA format,
 - `top_effect_size_extendors_fasta`- the same as `top_effect_size_extendors_tsv`, but SPLASH will extract extendors from TSV and store them in FASTA format,
 - `compactors_top_target_entropy_fasta`- the same as `compactors_top_target_entropy_tsv`, but SPLASH will extract compactors from TSV and store them in FASTA format,
 - `compactors_top_effect_size_bin_fasta` - the same as `compactors_top_effect_size_bin_tsv`, but SPLASH will extract compactors from TSV and store them in FASTA format.

# Failing post-processing
If one of the post-processing fails, it will not cause the whole SPLASH to fail but generate a warning message.

# Locations browsed by SPLASH to find JSON post-processing definition file
With `--postprocessing_item <path>`, one may define the absolute or relative path to the JSON post-processing definition file. If it's relative, it's relative to the current working directory, but if not found there, SPLASH will also check if it exists in the location relative to the main SPLASH script.
When SPLASH is installed, the content of the `postprocessing` directory is also copied to the install location.

# Example of JSON post-processing definition file
```
{
	"name": "blast",
	"test_run": "blastn -help",	
	"command": "blastn -outfmt \"6 qseqid stitle sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore sgi sacc slen staxids stitle\" -query {all_extendors_fasta} -remote -db nt -out blast_output.txt -evalue 0.01 -task blastn -dust no -word_size 24 -reward 1 -penalty -3 -max_target_seqs 5"
}
```
****Part below describes some procedures for our (SPLASH developers and Julia Salzman group) internal use****
***
# Examples in video

https://github.com/user-attachments/assets/692dc462-bed8-435c-9f1a-3f255372aa05



# Adding new post-processing and file organization recommendations
To add new post-processing, one should message us/post the GitHub issue about new post-processing, providing an appropriate JSON post-processing definition file and, if needed, a link to the GitHub repo containing the script/sources to run post-processing. 
 - Please keep in mind that we want to make this usable for any user; so we require the needed software to be on PATH. For the same reason, post-processings cannot contain absolute paths, for example, to some Sherlock resources, like `/oak/stanford/...`.
 - Let us know which post-processings should be added to a list of default ones.
 - For more complex post-processing (requiring additional code beyond the `command` field), it is recommended that a separate GitHub repository with post-processing code be created. 

This is how we will organize the code:
 - All JSON post-processing definitions files should be placed in the `postprocessing` directory.
 - In the case of complex post-processings using separate GitHub repositories, these repositories will be added as git submodules in `postprocessing\name`, where `name` should be the same as `name` field in JSON file.


# Publicly available tools as post-processing
If postprocessing uses popular, publicly available tools, such as blast, bowtie, STAR, and bwa, the user should have them installed and available on PATH. To quickly inform the user that something is missing, it's recommended to use `test_run`, which would fail if the given software is not available. The same applies when some interpreter/compiler is needed (like python, R, Julia)


# Extensions
Let us know if any other SPLASH output is needed in post-processing, and we will add this. In this context, I can think of a lookup table output, SATC files, and access to SPLASH package binaries (e.g., `satc_dump`), or (if/when) we integrate `satc_to_fasta` its output. For now, let's start with the above list of supported [placeholders](#subsection-supported-placeholders), and if needed, we will extend it.


