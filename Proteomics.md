# Protein Abundance Search Design

1. User has combined protein abundance - like file (combined_protein.tsv, https://fragpipe.nesvilab.org/docs/tutorial_fragpipe_outputs.html#combined_proteintsv)
  - PK: This may not be the exact output, Leo, who made FragPipe, sent us a related, but different version of this output
  - CT: This is the format we should expect (except we will request the row names are gene not gene|uniprot_id):
    <img width="376" alt="Screenshot 2023-09-05 at 1 56 09 PM"  src="https://github.com/bystrogenomics/bystro/assets/5543229/16a59001-fa09-4cfb-bfc2-fcddd69642a9">

2. We create a Python cli tool/api library function, which submits a batch request to filter the protein abundance file using a Bystro annotation.
  - This requires the user to first authenticate using our existing Python API for authentication
  - The batch submission requires:
    - user id
    - path to protein abundance file or multipart file upload stream of the protein abundance file if local (in v1 ok to support 1 only)
    - the job id
    - basename for the output
    - the query string query
  - The batch submission API function will follow the existing [create_job function](https://github.com/bystrogenomics/bystro/blob/ff8a5104abd32b0e21ab479f43dbcd3e54f1a0b8/python/python/bystro/api/cli.py#L166C5-L166C15), with the `payload` containing the filtering job basename, the query string query, and the `files` array containing the list of files (in our case this is 1 file)

3. The job is processed through our API server, which results in a beanstalkd submission to our cluster, where the filtering of the protein abundance file happens, resulting in a new protein abundance file written to disk, and a path for that file returned to the user.
  - We re-use the code (duplication is OK for v1) from bystro/search/save/handler.py for handling the scrolling through annotation index
  - We pull down the annotation index as in bystro/search/save/handler.py, and add the protein abundance values
  - We persist these values on EFS, return a path to the results

4. We create a Python CLI/API tool/library function to allow the user to pull down the filtered protein abundance results using the user id and the job basename.
  - Will require authentication just like item 2. See [get_job](https://github.com/bystrogenomics/bystro/blob/ff8a5104abd32b0e21ab479f43dbcd3e54f1a0b8/python/python/bystro/api/cli.py#L120) for another reference point. 
  - In our case we'll want the API to get a file stream response. If the user specifies a local file path to persist to, we persist to that file path, else write to stdout.

