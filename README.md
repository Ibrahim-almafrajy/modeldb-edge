# Spec2LM

Find a quantized model for a Raspberry Pi 5 (8 GB) under storage, memory, throughput, and MMLU constraints. This standalone edition ranks 128 published variants in the browser and includes measurements of five files on our Pi. The numeric request reader runs locally and needs no API key.

## Run locally

From the repository directory, with Python and pip installed:

```sh
python -m pip install -r requirements.txt
python -m uvicorn app:app --port 8000
```

Open [the finder](http://127.0.0.1:8000/). Try **4 GB for the model and ten tokens per second**. OLMoE ranks first among 27 qualifying published variants. Open its source rows to inspect the evidence.

The browser checks the SHA-256 digests in `assets/pi/current.json`. Published throughput, file size, and quantized MMLU come from the [Nyun AI Edge LLM Leaderboard, pinned revision](https://huggingface.co/spaces/nyunai/edge-llm-leaderboard/tree/bbd04e3942f7b267e031a47862df4a2822556dab). Selecting our Pi evidence uses the measured files' sizes and speeds and keeps published MMLU. Three files also have a measured peak memory value.
