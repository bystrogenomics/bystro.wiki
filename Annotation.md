# Bystro Annotator

The Bystro annotator is a program that adds information/features/annotations to genetic variants.

## Modifying Annotation Features
The features that Bystro can annotated are defined in a YAML configuration file. A somewhat simplified view of the YAML configuration is below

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
    - gnomad.exomes
    - dbSNP
    - clinvar
    tracks:
    - local_files:
      - chr*.fa.gz
      name: ref
      type: reference
    - build_author: ec2-user
      build_date: 2019-09-22T04:22:00
      local_files:
      - whole_genome_SNVs.tsv.chr*.organized-by-chr.txt.sorted.txt.gz
      name: cadd
      sorted: 1
      type: cadd
    - build_field_transformations:
        description: split [;]
        ensemblID: split [;]
        kgID: split [;]
        mRNA: split [;]
        protAcc: split [;]
        rfamAcc: split [;]
        spDisplayID: split [;]
        spID: split [;]
        tRnaName: split [;]
      features:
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
      join:
        features:
        - alleleID
        - phenotypeList
        - clinicalSignificance
        - type
        - origin
        - numberSubmitters
        - reviewStatus
        - chromStart
        - chromEnd
        track: clinvar
      local_files:
      - hg19.kgXref.chr*.gz
      name: refSeq
      type: gene
    - build_row_filters:
        AS_FilterStatus: == PASS
      features:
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
      fieldMap:
        AF: af
        AF_AFR: af_afr
        AF_AMR: af_amr
        AF_ASJ: af_asj
        AF_EAS: af_eas
        AF_FIN: af_fin
        AF_Female: af_female
        AF_Male: af_male
        AF_NFE: af_nfe
        AF_OTH: af_oth
        AF_SAS: af_sas
        AN: an
        AN_AFR: an_afr
        AN_AMR: an_amr
        AN_ASJ: an_asj
        AN_EAS: an_eas
        AN_FIN: an_fin
        AN_Female: an_female
        AN_Male: an_male
        AN_NFE: an_nfe
        AN_OTH: an_oth
        AN_SAS: an_sas
      local_files:
      - gnomad.genomes.r2.1.1.sites.*.vcf.bgz
      name: gnomad.genomes
      type: vcf
```

There are a number of moving pieces here, so let's focus on the piece related to adding or removing annotation features:
1. There is a top-level `tracks` object, which has 2 keys: `outputOrder` and `tracks`
2. The inner `tracks` is an array of track definitions. You can think of a track as a set of features that come from one input source, e.g. CADD, dbSNP, gnomAD, etc.
3. Each track has a few key properties:
  * `name` that 
2. The `outputOrder` must contain every `name