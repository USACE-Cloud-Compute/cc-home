# Run four events with Docker

Follow the [Trinity local workflow](../FFRD/trinity/local/README.md) through storm selection using synthetic data. You will produce two tables you can join by `event_number` to see the sampled failure elevations and storm assignment for each event. No cccli, registration, credentials or Trinity download is needed.

## Set up once

Use Docker with Linux containers and PowerShell or Bash. From the cc-home root, run these commands. The builds need internet access and use pinned plugin source revisions. Keep this directory as your working directory throughout.

```sh
cd tutorials/stand-alone
mkdir output
docker build -f Dockerfile.prod -t seed-generator-plugin:tutorial https://github.com/USACE-Cloud-Compute/seed-generator-plugin.git#c5330562454f94629ac952628ca450ee1cdc99ae
docker build -f Dockerfile.prod -t fragility-curve-plugin:tutorial https://github.com/USACE-Cloud-Compute/fragility-curve-plugin.git#eaef1eaa2570331ddad877efe9be5cf6b36e04ed
docker build -f Dockerfile.prod -t hms-mutator-plugin:tutorial https://github.com/USACE-Cloud-Compute/hms-mutator-plugin.git#42106735b341566046be1a555c1b6be9749e463e
```

Skip `mkdir` on repeat runs. On Linux, add `--user "$(id -u):$(id -g)"` after `docker run` if the container cannot write to `output`. Each run mounts this directory at `/model`. [The environment file](.env-mnt) selects the filesystem store and event identifier 1. Each `CC_PAYLOAD_ID` selects a folder containing a complete SDK payload. These actions process the whole example in one invocation each.

Run in order and stop if a command fails. Reruns overwrite results in the ignored `output` folder.

## 1. Generate fixed-length blocks

[Seed Generator](1-blocks/payload) divides four events into two blocks in one realization.

```sh
docker run --rm --network=none --env-file .env-mnt -e CC_PAYLOAD_ID=1-blocks -v "${PWD}:/model" seed-generator-plugin:tutorial
```

Open `output/blocks.json`. The first block spans events 1–2 and the second spans 3–4.

## 2. Generate seeds

[Generate seeds for both plugins](2-seeds/payload) from the blocks. Keep the plugin keys and their order intact. Editing the JSON with a tool that rounds large integers can change the simulation.

```sh
docker run --rm --network=none --env-file .env-mnt -e CC_PAYLOAD_ID=2-seeds -v "${PWD}:/model" seed-generator-plugin:tutorial
```

Check `output/seeds.json` for four entries. Each contains `fragilitycurveplugin` and `hms-mutator` seeds. Events in the same block share a block seed.

## 3. Sample system response

[Combine](3a-curves/payload) the [north](inputs/north.csv) and [south](inputs/south.csv) stage-probability curves into `output/combined.json`. Then [sample failure elevations](3b-response/payload) using the seeds from step 2.

```sh
docker run --rm --network=none --env-file .env-mnt -e CC_PAYLOAD_ID=3a-curves -v "${PWD}:/model" fragility-curve-plugin:tutorial
docker run --rm --network=none --env-file .env-mnt -e CC_PAYLOAD_ID=3b-response -v "${PWD}:/model" fragility-curve-plugin:tutorial
```

Expect `output/event-1.json` through `event-4.json` and four rows in `output/elevations.csv`. Compare the north and south columns. Events 1 and 2 share elevations, as do 3 and 4.

## 4–5. Inspect the supplied inputs

These steps need no commands. The [storm catalog](inputs/storms) contains eight empty DSS placeholders. HMS Mutator reads their filenames and uses [seasonal distributions](inputs/seasonality) for ST1 and ST2. The final payload names dry and wet calibration scenarios so the plugin can construct basin paths. This exercise skips catalog and basin record generation and ends before running HEC-HMS.

## 6. Find valid storm placements

[HMS Mutator](6-fishnets/payload) tests a 1,000-metre grid against the [region and watershed](inputs/spatial). All storms use the same example center, so a single fishnet called `Demo` serves the entire catalog.

```sh
docker run --rm --network=none --env-file .env-mnt -e CC_PAYLOAD_ID=6-fishnets -v "${PWD}:/model" hms-mutator-plugin:tutorial
```

Inspect `output/fishnets/AllStormsAllLocations.csv` for nine candidates. The four valid coordinates in `Demo.csv` have x and y values of ±500 metres.

## 6b. Sample storm transpositions

[Run best-estimate stochastic storm transposition](6b-transposition/payload) using the blocks, seeds, catalog and generated fishnet. This step runs independently of the failure elevations.

```sh
docker run --rm --network=none --env-file .env-mnt -e CC_PAYLOAD_ID=6b-transposition -v "${PWD}:/model" hms-mutator-plugin:tutorial
```

Check `output/best_estimate.csv` for events 1–4. Each storm filename should appear in the catalog and each coordinate pair in `Demo.csv`. For example, event 1 selects `20130601_72hr_ST2_04.dss` at (500, 500). Match that row to event 1 in `elevations.csv` for north and south elevations of approximately 10.814 and 20.335.
