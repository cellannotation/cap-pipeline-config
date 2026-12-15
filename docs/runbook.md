# Runbook: building `solr.json` from scratch

How to run the CAP ontology pipeline from a clean state, get `solr.json`, and publish it to the platform. It also covers what each Docker volume holds, and what automating the run in the platform's GCP projects would involve. Timings are in [pipeline_timing.md](pipeline_timing.md).

## What the pipeline does

`docker compose up -d` runs these services, each starting when the one before it has finished (`depends_on`), and **stops after dumps**, which writes `solr.json`:

```
triplestore ─┐
             └→ collectdata → updatetriplestore → dumps            (default: ends here, solr.json)

only with --profile local-check:
                                                  dumps ─┬→ obask-kb → updateprod      (Neo4j KB)
                                                         ├→ solr → updatesolr            (local Solr)
                                                         └→ ontology-search              (local search API)
```

| Service | Image | What it does |
|---|---|---|
| `triplestore` | `eclipse/rdf4j-workbench:5.0.2` | RDF4J server (port 8080) holding the `cap` repository |
| `collectdata` | `pipeline-collectdata` | Downloads the ontologies in `config/collectdata/vfb_fullontologies.txt` and the slices in `vfb_slices.txt`, merges and cleans them with ROBOT, and writes them as `.owl` and `.ttl.gz` |
| `updatetriplestore` | `pipeline-updatetriplestore` | Recreates the `cap` repository (`config/updatetriplestore/rdf4j.txt`) and uploads every `.ttl.gz` |
| `dumps` | `pipeline-dumps` | Runs the SPARQL constructs in `config/dumps/sparql/` against the triplestore, reasons over them, and builds **`solr.json`**, `pdb.owl` and the Neo4j CSVs |
| `obask-kb`, `updateprod` | `obask-kb`, `pipeline-updateprod` | *(local-check profile)* Local Neo4j (ports 7474/7687), loaded from the CSVs |
| `solr`, `updatesolr` | `solr:8.11`, `pipeline-updatesolr` | *(local-check profile)* Local Solr (port 8993), loaded from `solr.json` |
| `ontology-search` | `ontology-search` | *(local-check profile)* Local search API (port 8007) on top of that Solr |

**Only `triplestore`, `collectdata`, `updatetriplestore` and `dumps` are needed for `solr.json`, so only they run by default.** The services after dumps are behind the `local-check` compose profile. They build a local Neo4j, Solr and search API, which are only needed to try out an index before publishing it. To run them too, add `--profile local-check` to every `docker compose` command, for example `docker compose --profile local-check up -d`.

## Where things are stored

| Volume | Mounted as | Contents |
|---|---|---|
| `cap-pipeline-config_obask_data` | `/out` (collectdata, dumps), `/data` (updatetriplestore, updatesolr), `/input` (obask-kb, updateprod) | All pipeline files. See below. |
| `cap-pipeline-config_triplestore_data` | `/var/rdf4j` (triplestore) | The RDF4J `cap` repository. It's a memory store that is written to disk at shutdown (`TS_SYNC_DELAY=-1`), and it is dropped and rebuilt on every run. |
| `cap-pipeline-config_solr_data` | `/var/solr` (solr) | *(local-check profile only)* The local Solr cores `ontology` and `bdsdump` |
| *(none)* | `/data` inside `obask-kb` | *(local-check profile only)* The Neo4j database has **no volume**. It lives in the container and is lost when the container is removed. |

Inside `obask_data`:

| Path | Written by | Contents |
|---|---|---|
| `/*.owl`, `/*.owl.ttl.gz` | collectdata | One file per downloaded ontology and slice, merged and cleaned. The `.ttl.gz` files are what gets loaded into the triplestore. |
| `/seed.txt` | collectdata | Terms used to extract the slices |
| `/raw/` | dumps | SPARQL results (`*.ttl`), their OWL versions (`construct_*.owl`), `inferred_annotation.owl`, `unique_facets.owl` |
| `/dumps/solr.json` | dumps | **The Solr index file**, a JSON array of documents (about 170 MB) |
| `/dumps/obographs.json` | dumps | The input to `solr.json` |
| `/dumps/owlery.owl`, `/dumps/pdb.owl` | dumps | The reasoned ontology, and the merged ontology for Neo4j |
| `/dumps/csv_imports/` | dumps | Neo4j CSVs (`nodes_*.csv`, `relationship_*.csv`) and their load scripts (`transactions/*.neo4j`). dumps still builds these (pipeline-dumps always runs all its steps), but nothing uses them unless the `local-check` profile is on. |
| `/dumps/pipeline_dumps.log` | dumps | Start and end time, in epoch seconds, of each dumps step |

collectdata empties `/out` (everything except `local_ontologies`) at the start of every run, so old files don't survive into a new build even if the volume is kept. To see the volume sizes: `docker system df -v | grep cap-pipeline-config_`.

## Requirements

- Docker with the compose v2 plugin (`docker compose`).
- **Memory:** about 40 GB free. The heaviest steps are:
  - collectdata, which runs 4 ROBOT jobs at up to 8 GB of heap each (`PARALLEL_JOBS`, `PARALLEL_ROBOT_ARGS`);
  - dumps, which gives ROBOT and owl2neo4jcsv up to 20 GB (`ROBOT_ARGS`);
  - the triplestore (5 GB), which runs throughout.

  With the `local-check` profile, Neo4j (4 GB) and Solr also run after dumps.
- **CPU:** collectdata uses about 2 cores per job (8 with the default 4 jobs). The other steps are mostly single-threaded.
- **Network:** outbound access to `purl.obolibrary.org`, `raw.githubusercontent.com`, `purl.brain-bican.org` and `ghcr.io`.
- **Free host ports:** 8080 (also 7474, 7687, 8993 and 8007 with the `local-check` profile). The containers also have fixed names (`triplestore`, `solr`, `dumps` …), so only one copy of this stack can run on a host at a time.

## Run it from scratch

Run it inside tmux. The chain of steps is driven by the `docker compose` command itself, so if your SSH session drops, the step that's running finishes but the next one never starts. This happens with `up -d` too.

```sh
tmux new -s cap-config                     # or: tmux attach -t cap-config
cd cap-pipeline-config
git pull                                   # latest config
docker compose pull                        # latest images

docker compose --profile local-check down -v   # remove ALL containers (incl. local-check ones from older runs) AND volumes
docker compose up -d 2>&1 | tee ~/cap_config_run_$(date +%F).log
```

Detach with `Ctrl-b`, then `d`. Reattach later with `tmux attach -t cap-config`.

`down -v` is safe in this stack: every volume is rebuilt by the pipeline, and nothing needs to be kept between runs.

### Check on it

```sh
docker compose ps -a                        # each step: Up / Exited (0) / Exited (non-zero)
docker logs -f --tail 50 dumps              # follow one step
```

`solr.json` exists once dumps has passed its `obographs-solr` step, about 12 minutes into the build. The build is finished when `dumps` shows `Exited (0)`, after about 23 minutes. `triplestore` keeps running afterwards. Stop it with `docker compose down` once you've copied `solr.json` out; leave out `-v` if you might want to look at the files in the volumes.

### Check the result

```sh
docker compose ps -a                        # collectdata, updatetriplestore and dumps should show Exited (0)
```

After copying `solr.json` out (next section), count its documents. It's one JSON list:

```sh
python3 -c "import json; print(len(json.load(open('solr.json'))))"
```

The 15 Dec 2026 build gave 109,655 documents. A big drop usually means an ontology failed to download or a SPARQL construct came back empty. Check the collectdata and dumps logs.

**Trying the index locally first (optional):** run the build with `docker compose --profile local-check up -d` instead. That also loads a local Solr (port 8993), Neo4j (7474) and the search API (port 8007, about 3 more minutes):

```sh
curl -s "localhost:8993/solr/ontology/select?q=*:*&rows=0" | grep -o '"numFound":[0-9]*'
docker logs updateprod 2>&1 | grep -E "^ERROR|transaction\(s\) failed"
```

Reference values from the 15 Dec 2026 build:
- Solr: 109,655 documents.
- Neo4j: 110,316 nodes and 339,000 relationships.
- updateprod: only `relationship_depiction` fails, a known problem (OBASKTools/pipeline-dumps#17). It doesn't affect `solr.json`.

## Get `solr.json`

```sh
mv solr.json solr.json.bak 2>/dev/null      # keep the previous one
docker cp dumps:/out/dumps/solr.json ./
ls -lh solr.json                            # about 170 MB
```

`solr.json` is ignored by git (`.gitignore`), so it won't be committed by accident.

## Publish it to the platform

The platform reads exactly one object per environment: **`gs://cap-<env>-ols/solr/indexes/solr.json`**, where `<env>` is `gke-rc1`, `gke-rc2` or `gke-prod` (GCP projects `capv2-gke-rc1`, `capv2-gke-rc2`, `capv2-gke-prod`). Uploading needs the `Storage Object Admin` role on that bucket.

```sh
export ENV=gke-rc1
gcloud auth login
gcloud storage cp solr.json gs://cap-${ENV}-ols/solr/indexes/solr.json
```

Two things in the cell-annotation-platform repo pick it up:
- **Each deploy.** The `deploy-ontology-search-service` step in Cloud Build (`deploy/ci-cd/deploy-ci-cd.sh`, `ontology_search_service()`) compares the object's MD5 with its `lastmd5` metadata. If they differ, it posts the file to the `ontology` collection on the Solr VM (`solr-1`) through an SSH tunnel, then records the new MD5. **Nothing happens until the next deploy runs**; uploading the file alone doesn't reindex.
- **A fresh Solr disk.** At first boot the Solr image (`deploy/docker/images/solr/init.sh`) downloads the same object and indexes it.

The deploy step **adds and replaces documents but doesn't delete any**. If terms were removed from the ontologies, add a migration that runs `delete *:*`, following the existing release migrations in cell-annotation-platform's `server/services/ontology-search/migrations/`.

To index a Solr instance directly instead (local, or the live one through `gcloud compute ssh … -L 8984:localhost:8983`), use this repo's scripts, as described in the [README](../README.md):
- `solr_init.sh`: a new collection (schema plus index).
- `solr_index.sh`: re-index an existing one.

## Automating it on GCP

This section lists what the platform's GCP setup already offers. Nothing here has been built yet.

**What's already in place:**
- **The handoff:** one GCS object per environment (see above). An automated run only has to produce `solr.json` and upload it. Then it either triggers the platform's deploy, or runs `solr_index.sh` against the Solr VM itself.
- **Region:** `us-central1`. Container images live in Artifact Registry at `us-central1-docker.pkg.dev/<project>/docker-images/`.
- **Compute options:**
  - **Cloud Build**, which the platform already uses for CI/CD (`E2_HIGHCPU_32`: 32 vCPU but only **32 GB RAM**, 3-hour limit). Its service account already has `storage.admin` on the `cap-<env>-ols` bucket. The memory is the catch: with the defaults the pipeline wants about 40 GB, so run it with fewer collectdata jobs (`PARALLEL_JOBS=2`) and a smaller dumps heap (`ROBOT_ARGS=-Xmx16G`), and test that it still completes.
  - **A Compute Engine VM** sized for the job (for example 16 vCPU / 64 GB), started for the run and deleted afterwards. That's the closest match to how the pipeline runs today. Note that the Solr VM (`e2-standard-4`) is too small to run the pipeline.
  - **A Kubernetes Job or CronJob** on the platform's GKE cluster (one large node pool, using workload identity through the `gke-workload` service account), following the existing `embeddings-cron` CronJob. The pipeline is a docker-compose stack, though, so on Kubernetes each service would have to become a container in a Job, with a shared volume. That's more work than the other two options.
- **Scheduling:** the platform has no Cloud Scheduler, Cloud Run jobs or Workflows set up today. The only scheduled job is a Kubernetes CronJob.
- **Credentials:** GitHub Actions in `cellannotation` repos can authenticate to GCP through workload identity federation (pool `gh-actions-pool`, service account `github-wif`). That service account is bound only to `cell-annotation-platform` and `cap-seurat-service`, so running from this repo would need a binding for `cellannotation/cap-pipeline-config` added in the platform's Terraform (`06-other-iam-policies.tf`).

**Things to change in this repo first:**
- **`container_name`** is fixed for every service (`triplestore`, `solr`, `dumps` …). Remove these, so compose names containers per project and two runs can't clash on one host.
- **`config/dumps/config.env` has a stale `VFB_CONFIG`** pointing at a file that no longer exists (it returns 404). pipeline-dumps doesn't read that variable (it uses `config/dumps/neo4j2owl-config.yaml`), but it's misleading.
- **Neo4j has no volume.** That's fine for an automated `solr.json` run, which doesn't need Neo4j at all, but worth knowing.

**Possible savings for an automated run:**
- **Only what `solr.json` needs runs by default.** The Neo4j and local Solr services are behind the `local-check` profile, so an automated `docker compose up -d` already skips them.
- **Stop dumps after `solr.json`:** dumps itself still builds `pdb.owl` and the Neo4j CSVs, about 7.5 min. Stopping after `solr.json` would need a small change in pipeline-dumps, which always runs `make all` today.

**A possible flow:** start a VM with Docker (or a Cloud Build run with reduced memory settings) → `git clone` this repo → `docker compose up -d` → wait for dumps to exit 0 → check that `solr.json` has a sensible number of documents → `gcloud storage cp` it to the target environment's bucket → trigger the platform deploy, or index the Solr VM directly → delete the VM.
