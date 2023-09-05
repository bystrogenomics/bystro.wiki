# Protein Abundance Search Design

1. User has combined protein abundance file (combined_protein.tsv, https://fragpipe.nesvilab.org/docs/tutorial_fragpipe_outputs.html#combined_proteintsv)
2. Using our Python API, submits a batch request to join this protein abundance file on a job (by job name, or id) after authenticating with our Python API.
  - The batch submission requires:
    - user id
    - path to protein abundance file or multipart file upload stream of the protein abundance file if local (in v1 ok to support 1 only)
    - the job id (need the user to be able to look up the job by name)
    - the mapping from sample to protein abundance data (CT: suggests we may want a corresponding frappe 
3. The job is processed through our API server, which results in a beanstalkd submission to our cluster, where the processing happens
4. We re-use the code (duplication is OK for v1) from bystro/search/save/handler.py for handling the scrolling through annotation index
5. We pull down the annotation index as in bystro/search/save/handler.py, and add the protein abundance values
6. We persist these values, return a path to the results (could be an index id) and allow a user to search them

