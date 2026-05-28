# ADR 0001: Reproducibility strategy for NorthStar models

## Context

Models currently live in S3 as files like `eta_v2_FINAL.onnx`. There's no record
of what code, data, or environment produced any of them. When something breaks in
production, we can't trace it back to the training conditions or compare against a
previous version — because we have no previous version in any meaningful sense.

## Decision

For environment, we run training inside Docker images where the base image is
pinned by SHA-256 digest in the Dockerfile (`python:3.11.4@sha256:<digest>`), not
by tag — tags can be silently overwritten upstream. The final built training image
gets pushed to ECR, and its digest is logged as `docker_image_digest` in MLflow on
every run. That digest is what actually ties a training job to a specific
environment.

For data, we use DVC backed by S3. DVC tracks files by content hash, not filename
or timestamp, so a silent overwrite doesn't go undetected. The `dvc.lock` file
gets committed to git alongside training code, which binds a specific dataset
version to a specific code version. Training pipelines run `dvc pull` before
anything else. We log two separate hashes — `dataset_hash` for the training
parquet and `eval_set_hash` for the frozen eval set — because the frozen eval set
is its own integrity concern. If it mutates quietly, every cross-version metric
comparison becomes invalid without anyone noticing.

For code, we log the git SHA from HEAD as `git_sha` in MLflow on every run. CI
checks `git status --porcelain` before training starts — if the output is
non-empty, the run fails. We specifically don't rely on `git diff --exit-code`
alone because it doesn't catch untracked files, and an untracked config file could
influence training without the diff check ever seeing it.

For randomness, seeds come from a `TRAINING_SEED` environment variable (default:
`42`) logged as an MLflow param. We use `numpy.random.default_rng(seed)` rather
than the legacy `numpy.random.seed()` — the legacy function sets global state
that isn't thread-safe in multi-threaded pipelines. The seed gets passed
explicitly as `random_state` to every sklearn estimator. If PyTorch gets
introduced, `torch.manual_seed`, `torch.cuda.manual_seed_all`, and
`torch.backends.cudnn.deterministic = True` go into the same initialization block.

## Alternatives rejected

- **S3 timestamps** don't tell you what the data contains, only when it was
  written. A backfill changes the training data without changing the S3 path —
  two runs pointing to the same path are no longer comparable.
- **Conda `environment.yml`** doesn't resolve consistently across platforms.
  The same file produces different transitive packages on macOS vs the Linux
  training instances. Docker with a pinned digest removes that variable.
- **MLflow autolog** captures model params and some metrics but doesn't touch
  the dataset, the frozen eval set, or the execution environment. It's useful,
  but it's not a reproducibility strategy.

## Consequences

- Registry-eligible training runs have to go through CI. Local `python train.py`
  is still fine for experimentation, but nothing it produces can be promoted.
- Updating a Python dependency means a new Docker build, push to ECR, digest
  capture, and pipeline config update — not a one-liner anymore.
- `dvc pull` adds time proportional to dataset size. Fine at current scale;
  worth revisiting if the ETA training dataset grows past ~50GB.

## Revisit if

We onboard a model under regulatory oversight — insurance pricing, fraud scoring
— that requires tamper-evident provenance logs. At that point MLflow and DVC
won't be enough and we'd need a dedicated ML metadata store.