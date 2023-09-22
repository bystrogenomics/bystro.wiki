# Bystro Annotator

The Bystro annotator is a program that adds information/features/annotations to genetic variants.

## Modifying Annotation Features
The features that Bystro can annotate are defined in a YAML configuration file. This is a static definition of the maximum set of features that Bystro can provide, and this YAML is passed as an argument during annotation.

A somewhat simplified view of the YAML configuration is below

```yaml
---
  assembly: hg38
  chromosomes:
  - chr1
  database_dir: /path/to/embedded/database
  fileProcessors:
    snp:
      args: --emptyField ! --minGq .95
      program: bystro-snp
    vcf:
      args: --emptyField ! --sample %sampleList% --keepPos --keepId
      program: bystro-vcf
  files_dir: /path/to/raw/files
  statistics:
    dbSNPnameField: dbSNP.name
    exonicAlleleFunctionField: refSeq.exonicAlleleFunction
    outputExtensions:
      json: .statistics.json
      qc: .statistics.qc.tsv
      tab: .statistics.tsv
    programPath: bystro-stats
    refTrackField: ref
    siteTypeField: refSeq.siteType
  temp_dir: /tmp
  tracks:
    outputOrder:
    - ref
    - refSeq
    - cadd
    - gnomad.genomes
    - clinvar
    tracks:
    - name: ref
      type: reference
    - name: cadd
      type: cadd
    - features:
      - name
      - name2
      - description
      - kgID
      - mRNA
      - spID
      - spDisplayID
      - protAcc
      - rfamAcc
      - tRnaName
      - ensemblID
      name: refSeq
      type: gene
    - features:
      - alt
      - id
      - af: number
      - an: number
      - an_afr: number
      - an_amr: number
      - an_asj: number
      - an_eas: number
      - an_fin: number
      - an_nfe: number
      - an_oth: number
      - an_sas: number
      - an_male: number
      - an_female: number
      - af_afr: number
      - af_amr: number
      - af_asj: number
      - af_eas: number
      - af_fin: number
      - af_nfe: number
      - af_oth: number
      - af_sas: number
      - af_male: number
      - af_female: number
      name: gnomad.genomes
      type: vcf
```

There are a number of moving pieces here, so let's focus on the piece related to adding or removing annotation features:
1. There is a top-level `tracks` object, which has 2 keys: `outputOrder` and `tracks`
2. The inner `tracks` is an array of track definitions. You can think of a track as a set of features that come from one input source, e.g. CADD, dbSNP, gnomAD, etc.
3. Each track has a few key properties:
  * `name` that defines the track name
  * `type` one of a series of types (e.g. sparse, gene, vcf, cadd, etc.) , which we'll describe in a separate section of this document
  * `features` for tracks that have more than 1 grouping of information (such as refSeq, which has the transcript `name`, the gene label in `name2`, the transcript description in `description` and so on)
4. The `outputOrder` must contain every list `name` in the inner `tracks` array

YAML configuration files can be modified. Adding to them (defining new tracks or features) requires a build step, which pre-compiles the track's input data into a super fast embedded database, which enables millions of queries per minute on even modest machines.

But removing annotations is quite a bit easier. Let's say you were using the above YAML and didn't really care about the `description` annotation in the `refSeq` track, which contains a long-form description of a transcript. Just remove the line `- description` from the `name: refSeq` track's `features` array.

Similarly, entire tracks can be dropped. If we wanted to annotate our VCF without CADD scores, we would remove:

```yaml
    - name: cadd
      type: cadd
```

from the inner `tracks` array, and remove `- cadd` from `outputOrder`.