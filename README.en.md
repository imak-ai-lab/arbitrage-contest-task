# Spot Arbitrage Contest

[Русский](README.md) · **English**

Write a Python strategy for taker–taker arbitrage between two spot exchanges.
Buy the asset on one exchange and sell it on the other while accounting for
fees, latency, and available order book depth.

In the real-data evaluation, each entry must be paired. If fills leave residual
exposure, hedge it within two seconds. [Trading rules (Russian)](docs/strategy-contract.md).

[Participation and fair play policy (Russian)](docs/fair-play.md).

This repository contains the local evaluator (`spot_contest`), example
strategies, and instructions.

For technical or organizational questions, open a
[GitHub issue](https://github.com/imak-ai-lab/arbitrage-contest-task/issues)
or start a topic in the **Forum** on the
[Codabench competition page](https://www.codabench.org/competitions/18505/).

The Parquet files, manifest, and configuration are in the **Files** section on
Codabench. [Competition files](https://www.codabench.org/competitions/18505/) ·
[Real-data evaluation rules (Russian)](docs/real-data-test.md).

## Competition phases

All dates and times use Moscow time (MSK, UTC+3).

| Phase | Starts | Ends |
|---|---|---|
| Development | November 20, 2026, 00:00 | January 15, 2027, 23:59 |
| Final | January 16, 2027, 00:00 | January 16, 2027, 23:59 |

Development submissions are evaluated on multiple independent episodes from a private validation dataset.

During Development, participants build and submit strategies and compare
preliminary results on the leaderboard. Each participant can submit up to 15
times per day and 400 times during the phase.

In the Final, the organizers evaluate submissions frozen by the end of
Development on the same private data. Interim results are hidden. The
organizers will announce how final submissions are selected and evaluated
before Development closes.

[Competition phases on Codabench](https://www.codabench.org/competitions/18505/).

## Task and scoring

Your strategy receives market events and execution reports and returns limit
IOC orders. The score accounts for trading fees and the cost of restoring the
starting inventory on each exchange. Higher is better.
[Score calculation (Russian)](docs/architecture.md#итоговый-результат).

## Run locally

You need Git and Python 3.9 or later. Python 3.11 is recommended. The commands
below are for Linux and macOS. On Windows, use WSL2. For Docker runs, install
Docker Engine or Docker Desktop.

```bash
git clone https://github.com/imak-ai-lab/arbitrage-contest-task.git
cd arbitrage-contest-task
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -c requirements.lock -e .

# Generate a synthetic example
.venv/bin/python -m spot_contest demo --output data/demo
cp -R examples/kalman_pairs my_strategy

# Run your strategy without Docker
.venv/bin/python -m spot_contest evaluate \
  --config data/demo/config.json --data data/demo/events.jsonl \
  --submission my_strategy --output runs/debug-001 --runner subprocess
```

The `subprocess` runner executes code without file system or network
isolation. Use it for your own strategy. Before submitting, test your strategy
in Docker, which is also used for server evaluation.

```bash
docker build -f Dockerfile.strategy -t spot-contest-strategy:0.1.0 .
.venv/bin/python -m spot_contest evaluate \
  --config data/demo/config.json --data data/demo/events.jsonl \
  --submission my_strategy --output runs/docker-001
```

Use a new `--output` directory for each run. You only need to run `demo` once.
The short demo checks that the strategy loads and works with the API. To test
how the Kalman example trades, use the one-hour quickstart episode from Train.

| Output file | Contents |
|---|---|
| `runs/<run>/scores.json` | Score, PnL, fees, and other metrics |
| `runs/<run>/result.json` | Balances and end-of-episode inventory restoration |
| `runs/<run>/audit.jsonl` | Events, orders, and executions |
| `runs/<run>/run.json` | Run status and error details if it failed |

## Codabench data

Download the Train archive from **Files** and extract it to `data/train/`.
[Codabench competition](https://www.codabench.org/competitions/18505/).

The archive contains Parquet files, the `sources.json` manifest, `config.json`,
and a ready-to-run one-hour episode at `quickstart/events.jsonl`. Use the
[current real-data evaluation config](examples/real-test-config.json) for local
evaluation.

Run the one-hour episode directly.

```bash
.venv/bin/python -m spot_contest evaluate \
  --config examples/real-test-config.json --data data/train/quickstart/events.jsonl \
  --submission my_strategy --output runs/quickstart-001
```

For the full Parquet dataset, first use `prepare` to generate an
`events.jsonl` file for evaluation.

```bash
.venv/bin/python -m pip install -c requirements.lock -e '.[parquet]'
.venv/bin/python -m spot_contest prepare \
  --manifest data/train/sources.json --output data/train/events.jsonl
.venv/bin/python -m spot_contest validate \
  --config examples/real-test-config.json --data data/train/events.jsonl
.venv/bin/python -m spot_contest evaluate \
  --config examples/real-test-config.json --data data/train/events.jsonl \
  --submission my_strategy --output runs/train-001
```

Server evaluation follows the competition rules. For the source file formats,
see the [data contract (Russian)](docs/data-contract.md).

## Strategy and submission

The `my_strategy/strategy.py` file must define a `Strategy` class with
`on_start(config, portfolio)`, `on_market_event(event, portfolio)`, and
`on_execution_report(report, portfolio)` methods.

Each method returns a list of orders or `None`. Prices and quantities are
passed as strings. Timestamps are in nanoseconds.
[Full strategy API (Russian)](docs/strategy-contract.md).

- [Kalman](examples/kalman_pairs/README.md) predicts the spread, handles partial
  fills, and hedges residual exposure. It includes a trained model and is ready
  to run.
- [Baseline](examples/baseline/strategy.py) is a simple arbitrage strategy with
  a fee filter. It hedges remaining exposure after receiving reports for both
  legs. If fresh liquidity is unavailable, it tries again on the next snapshot.

The strategy runtime uses Python 3.11 and the standard library. Network access
and package installation are unavailable during evaluation. Additional
libraries are available only if the organizers have included them in the runtime.

For the Kalman example, put all four files at the root of the ZIP archive.

```bash
cd my_strategy
../.venv/bin/python -m zipfile -c ../submission.zip \
  strategy.py execution.py parameters.json model.json
cd ..
.venv/bin/python -m zipfile -l submission.zip
```

The baseline needs only `strategy.py`. Include any modules or model weights
your strategy requires, preserving their relative paths.

Exclude the evaluator, datasets, `.venv`, credentials, and output files from
the archive. The limits are 64 MiB compressed, 1 GiB extracted, and 10,000 files.
Symbolic links and paths outside the archive are prohibited.

Register on Codabench and open **My Submissions**. Upload `submission.zip` and
wait for **Finished** and a score. If the strategy fails or exceeds the time
limit, the submission is marked **Failed** without a score.
