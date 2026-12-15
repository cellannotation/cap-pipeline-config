# Pipeline timing

How long a CAP pipeline build takes, step by step, and where the time went before the December 2026 speed-ups. See [runbook.md](runbook.md) for how to run it.

## Current build (15 Dec 2026)

A fresh build: new, empty Docker volumes, `docker compose up -d`, on a shared 64-core build server under light load.

Images and settings used:
- pipeline-collectdata 1.2.0, with `PARALLEL_JOBS=4`.
- pipeline-updatetriplestore 0.1.4, with `TS_SYNC_DELAY=-1` and `TS_POST_SLEEP=0`.
- pipeline-dumps 1.1.2, with owl2neo4jcsv (neo4j2owl) 2.1.2.
- RDF4J workbench 5.0.2.

| Step | Time |
|---|---|
| collectdata (12 ontologies, 4 jobs) | 3m50s |
| updatetriplestore (12 files) | 45s |
| **dumps** (writes `solr.json`) | **18m10s** |
| obask-kb start-up until healthy | 37s |
| updatesolr (alongside updateprod) | 2m08s |
| updateprod (loads Neo4j) | 2m35s |
| **Total** | **26m00s** |

`solr.json` is ready about **12 min** into the build, partway through dumps. The steps after it, which build `pdb.owl`, the Neo4j CSVs and the local Neo4j and Solr instances, aren't needed for `solr.json`.

### Inside dumps

| Dumps step | Time |
|---|---|
| construct_all SPARQL query | 32s |
| `robot reason` → construct_all.owl | 2m51s |
| `robot filter` → owlery.owl | 59s |
| 15 small SPARQL constructs (Species, Organ, Assay, Sex, Disease, six taxa, Cell, Dhba, inSubset, …) | 23s |
| infer-annotate nodeLabel | 31s |
| infer-annotate uniqueFacets | 2m53s |
| `robot merge` → obographs.json | 1m06s |
| obographs-solr.py → **solr.json** | 1m03s |
| `robot merge` → pdb.owl | 1m43s |
| owl2neo4jcsv → Neo4j CSVs | 5m50s |

The output of that build:
- Solr: 109,655 documents.
- Neo4j: 110,316 nodes and 339,000 relationships.
- updateprod reports one failed transaction, `relationship_depiction`, a known problem (OBASKTools/pipeline-dumps#17). It doesn't affect `solr.json`.

## What changed in December 2026

| Change | Where | Effect on CAP |
|---|---|---|
| neo4j2owl no longer scans every node to look up an IRI | neo4j2owl #5 and #9, in pipeline-dumps 1.1.1+ | owl2neo4jcsv step: **1h28m → 5m50s** (October 2025 image against now, on similar data of about 1.69M axioms) |
| collectdata runs its per-file ROBOT steps in parallel, parses each file once per stage, and skips the debug files | pipeline-collectdata #12, release 1.2.0 | collectdata: 3m50s now. No CAP measurement from before. |
| updatetriplestore no longer pauses 5 s after each upload, and syncs the store to disk only at shutdown | pipeline-updatetriplestore #7 (0.1.4) and this repo's #108 | updatetriplestore: 45s now. The pauses alone used to add 12 × 5 s = 1 min. |

There's no earlier full CAP build left to compare every step with. For a larger reference, the CL_KG pipeline, which uses the same images on about 200 ontologies, went from about 22 h to about 60 min with the same changes.

## Possible further savings

- **Stop dumps after `solr.json`.** If only `solr.json` is needed, building `pdb.owl` and the Neo4j CSVs costs about 7.5 min, and running Neo4j and updateprod about 3 more. pipeline-dumps always runs `make all` today, so this would need a small change there.
- **infer-annotate uniqueFacets** takes 2m53s, against 31s for the nodeLabel run on the same input. It's worth a look.
- **`make -j` in dumps:** run the independent ROBOT steps at the same time (OBASK performance idea #1).
