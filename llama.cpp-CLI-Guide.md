# llama.cpp CLI Guide

> A friendly field guide for running local language models with `llama-cli`.

![Status](https://img.shields.io/badge/status-ready_to_use-00A699) ![Tool](https://img.shields.io/badge/tool-llama_cli-FF5A5F) ![Format](https://img.shields.io/badge/format-GitHub_Wiki-484848)

---

## Start here

`llama-cli` is the command line entry point for experimenting with most llama.cpp features. Use it when you want to run a local model, chat with a model, test prompts, tune performance, use multimodal inputs, or script one shot generations.

```bash
llama-cli -m model.gguf
```

### The mental model

| Area | What it controls | Most useful flags |
|---|---|---|
| Model | Which model loads and where it comes from | `-m`, `-hf`, `--offline` |
| Prompt | What the model receives | `-p`, `-f`, `-sys`, `-cnv` |
| Output | How much the model writes | `-n`, `--temp`, `--top-p` |
| Speed | CPU, GPU, batching, memory | `-t`, `-ngl`, `-fa`, `-b` |
| Quality | Sampling, repetition, grammar, JSON | `--repeat-penalty`, `-j`, `--grammar-file` |
| Debugging | Logs, timings, devices, prompt inspection | `--verbose`, `--show-timings`, `--list-devices` |

> [!TIP]
> New to llama.cpp? Start with `-m`, `-p`, `-n`, `--temp`, and `-ngl`. Add advanced flags only when you have a specific problem to solve.

---

## Quick recipes

### Chat with a local model

```bash
llama-cli -m model.gguf -cnv
```

### One shot answer

```bash
llama-cli -m model.gguf -p "Explain DNS like I am new to networking" -n 200 --temp 0.3
```

### Use all available GPU layers

```bash
llama-cli -m model.gguf -ngl all -fa auto
```

### Ask for JSON

```bash
llama-cli -m model.gguf \
  -p "Return a city and country" \
  -j '{"type":"object","properties":{"city":{"type":"string"},"country":{"type":"string"}},"required":["city","country"]}'
```

### Run from Hugging Face

```bash
llama-cli -hf ggml-org/gemma-3-1b-it-GGUF:Q4_K_M
```

---

## Placeholders

| Placeholder | Meaning |
|---|---|
| `N` | A number |
| `FNAME`, `FILE` | A local file path |
| `PROMPT` | Text you provide |
| `TYPE` | One accepted value from a list |
| `TOKEN` | Usually a private access token |
| `on`, `off`, `auto` | Enable, disable, or let llama.cpp decide |

---

<details open>
<summary><strong>1. Help, basics, and prompt input</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-h`, `--help`, `--usage` | Prints the full help screen and exits. | `llama-cli --help` |
| `--version` | Shows build and version information. | `llama-cli --version` |
| `--license` | Shows license and dependency information. | `llama-cli --license` |
| `-cl`, `--cache-list` | Shows models already saved in the local cache. | `llama-cli --cache-list` |
| `--completion-bash` | Prints a Bash completion script. | `llama-cli --completion-bash` |
| `--verbose-prompt` | Prints the processed prompt before generation. Helpful when debugging chat templates. | `llama-cli -m model.gguf --verbose-prompt -p "Hello"` |
| `-p`, `--prompt PROMPT` | Sends text directly as the prompt. | `llama-cli -m model.gguf -p "Write a haiku"` |
| `-f`, `--file FNAME` | Reads the prompt from a text file. | `llama-cli -m model.gguf -f prompt.txt` |
| `-bf`, `--binary-file FNAME` | Reads a binary prompt file. Useful for low level testing. | `llama-cli -m model.gguf -bf prompt.bin` |
| `-e`, `--escape`, `--no-escape` | Decides whether sequences like `\n` become real line breaks. | `llama-cli -m model.gguf -e -p "Line one\nLine two"` |
| `--perf`, `--no-perf` | Turns internal performance reporting on or off. | `llama-cli -m model.gguf --perf -p "Test"` |

</details>

---

<details open>
<summary><strong>2. CPU, batching, and processing performance</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-t`, `--threads N` | Number of CPU threads used while generating tokens. | `llama-cli -m model.gguf -t 8` |
| `-tb`, `--threads-batch N` | Number of CPU threads used while reading and processing the prompt. | `llama-cli -m model.gguf -t 8 -tb 12` |
| `-C`, `--cpu-mask M` | Pins generation threads to specific CPU cores using a hexadecimal mask. | `llama-cli -m model.gguf --cpu-mask ff` |
| `-Cr`, `--cpu-range lo-hi` | Pins generation threads to a range of CPU cores. | `llama-cli -m model.gguf --cpu-range 0-7` |
| `--cpu-strict <0\|1>` | Strictly enforces CPU placement when set to `1`. | `llama-cli -m model.gguf --cpu-range 0-7 --cpu-strict 1` |
| `--prio N` | Sets process or thread priority. Use carefully. | `llama-cli -m model.gguf --prio 2` |
| `--poll <0...100>` | Controls how actively threads wait for work. Higher values may reduce latency but use more CPU. | `llama-cli -m model.gguf --poll 75` |
| `-Cb`, `--cpu-mask-batch M` | CPU mask for prompt processing. | `llama-cli -m model.gguf --cpu-mask-batch ff00` |
| `-Crb`, `--cpu-range-batch lo-hi` | CPU range for prompt processing. | `llama-cli -m model.gguf --cpu-range-batch 8-15` |
| `--cpu-strict-batch <0|1>` | Strict CPU placement for prompt processing. | `llama-cli -m model.gguf --cpu-strict-batch 1` |
| `--prio-batch N` | Priority for prompt processing work. | `llama-cli -m model.gguf --prio-batch 2` |
| `--poll-batch <0|1>` | Polling behavior for prompt processing. | `llama-cli -m model.gguf --poll-batch 1` |
| `-b`, `--batch-size N` | Logical maximum batch size. Bigger can process prompts faster but uses more memory. | `llama-cli -m model.gguf -b 2048` |
| `-ub`, `--ubatch-size N` | Physical batch size used internally. Lower this if you run out of memory. | `llama-cli -m model.gguf -ub 256` |
| `--numa TYPE` | Optimizes for multi socket or NUMA machines. Values include `distribute`, `isolate`, and `numactl`. | `llama-cli -m model.gguf --numa distribute` |

> [!NOTE]
> For a normal desktop, try `-t` first. For big prompts, tune `-tb`, `-b`, and `-ub` next.

</details>

---

<details open>
<summary><strong>3. Context, output length, and memory behavior</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-c`, `--ctx-size N` | Sets the context window. Larger values let the model see more text but use more memory. | `llama-cli -m model.gguf -c 8192` |
| `-n`, `--predict`, `--n-predict N` | Sets how many new tokens to generate. `-1` keeps going until stopped. | `llama-cli -m model.gguf -n 200 -p "Summarize photosynthesis"` |
| `--keep N` | Preserves N tokens from the start of the prompt when context fills. Useful for keeping a system instruction. | `llama-cli -m model.gguf --keep 128` |
| `--swa-full` | Uses a full size sliding window attention cache. Can help compatible models but uses more memory. | `llama-cli -m model.gguf --swa-full` |
| `--mlock` | Asks the operating system to keep the model in RAM instead of swapping it to disk. | `llama-cli -m model.gguf --mlock` |
| `--mmap`, `--no-mmap` | Enables or disables memory mapping the model file. | `llama-cli -m model.gguf --no-mmap` |
| `-dio`, `--direct-io`, `-ndio`, `--no-direct-io` | Enables or disables Direct IO for model loading. Advanced file loading option. | `llama-cli -m model.gguf --direct-io` |
| `-np`, `--parallel N` | Sets the number of parallel sequences to decode. Mostly for advanced parallel use. | `llama-cli -m model.gguf -np 2` |

</details>

---

<details>
<summary><strong>4. Attention, RoPE, YaRN, and long context tuning</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-fa`, `--flash-attn [on|off|auto]` | Uses Flash Attention when supported. Often improves speed or memory use. | `llama-cli -m model.gguf -fa on` |
| `--rope-scaling {none,linear,yarn}` | Chooses the RoPE scaling method for longer context. | `llama-cli -m model.gguf --rope-scaling yarn` |
| `--rope-scale N` | Scales context by a factor. | `llama-cli -m model.gguf --rope-scale 2` |
| `--rope-freq-base N` | Sets RoPE base frequency. Advanced compatibility and long context tuning. | `llama-cli -m model.gguf --rope-freq-base 10000` |
| `--rope-freq-scale N` | Sets RoPE frequency scale. Smaller values can expand context. | `llama-cli -m model.gguf --rope-freq-scale 0.5` |
| `--yarn-orig-ctx N` | Original context size used for YaRN scaling. | `llama-cli -m model.gguf --yarn-orig-ctx 4096` |
| `--yarn-ext-factor N` | YaRN extrapolation mix factor. | `llama-cli -m model.gguf --yarn-ext-factor 1` |
| `--yarn-attn-factor N` | YaRN attention magnitude scaling. | `llama-cli -m model.gguf --yarn-attn-factor 1` |
| `--yarn-beta-slow N` | YaRN slow correction value. | `llama-cli -m model.gguf --yarn-beta-slow 1` |
| `--yarn-beta-fast N` | YaRN fast correction value. | `llama-cli -m model.gguf --yarn-beta-fast 32` |

> [!IMPORTANT]
> Leave these at model defaults unless the model card or release notes tell you to change them.

</details>

---

<details>
<summary><strong>5. KV cache and cache data type</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-kvo`, `--kv-offload`, `-nkvo`, `--no-kv-offload` | Moves the KV cache to GPU when possible, or keeps it off GPU. | `llama-cli -m model.gguf --kv-offload` |
| `-ctk`, `--cache-type-k TYPE` | Data type for the K part of KV cache. Lower precision can save memory. | `llama-cli -m model.gguf -ctk q8_0` |
| `-ctv`, `--cache-type-v TYPE` | Data type for the V part of KV cache. Lower precision can save memory. | `llama-cli -m model.gguf -ctv q8_0` |
| `-dt`, `--defrag-thold N` | Old KV cache defragmentation threshold. Marked as deprecated. | `llama-cli -m model.gguf -dt 0.1` |

</details>

---

<details open>
<summary><strong>6. GPU, devices, and model offload</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-dev`, `--device <dev1,dev2,...>` | Chooses devices for offloading. Use `none` to avoid offloading. | `llama-cli -m model.gguf --device CUDA0` |
| `--list-devices` | Prints available devices and exits. | `llama-cli --list-devices` |
| `-ngl`, `--gpu-layers`, `--n-gpu-layers N` | Number of model layers to place in GPU memory. Use `all` when the model fits. | `llama-cli -m model.gguf -ngl all` |
| `-sm`, `--split-mode {none,layer,row}` | Decides how to split work across multiple GPUs. | `llama-cli -m model.gguf -sm layer` |
| `-ts`, `--tensor-split N0,N1,N2,...` | Sets the proportion of model data assigned to each GPU. | `llama-cli -m model.gguf -ts 3,1` |
| `-mg`, `--main-gpu INDEX` | Chooses the main GPU index for some split modes. | `llama-cli -m model.gguf -mg 0` |
| `-fit`, `--fit [on\|off]` | Lets llama.cpp adjust unset values to fit device memory. | `llama-cli -m model.gguf --fit on` |
| `-fitt`, `--fit-target MiB0,MiB1,...` | Memory margin to leave free per device when using fit mode. | `llama-cli -m model.gguf --fit-target 1024` |
| `-fitc`, `--fit-ctx N` | Minimum context size allowed when fit mode adjusts settings. | `llama-cli -m model.gguf --fit-ctx 4096` |
| `--op-offload`, `--no-op-offload` | Offloads host tensor operations to device when possible. | `llama-cli -m model.gguf --op-offload` |
| `--no-host` | Bypasses host buffer to allow extra buffers. Advanced memory tuning. | `llama-cli -m model.gguf --no-host` |
| `--repack`, `-nr`, `--no-repack` | Enables or disables weight repacking. Usually leave enabled. | `llama-cli -m model.gguf --no-repack` |
| `-ot`, `--override-tensor <pattern>=<buffer>,...` | Forces selected tensors to a specific buffer type. Advanced device placement. | `llama-cli -m model.gguf -ot blk.0.*=CPU` |
| `--check-tensors` | Checks model tensor data for invalid values. Useful for diagnosing a damaged model file. | `llama-cli -m model.gguf --check-tensors` |

> [!TIP]
> The safest GPU tuning flow is `--list-devices`, then `-ngl all`, then reduce layers if you run out of memory.

</details>

---

<details>
<summary><strong>7. Mixture of Experts models</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-cmoe`, `--cpu-moe` | Keeps all MoE expert weights on CPU. Saves GPU memory. | `llama-cli -m moe.gguf --cpu-moe` |
| `-ncmoe`, `--n-cpu-moe N` | Keeps MoE expert weights from the first N layers on CPU. | `llama-cli -m moe.gguf --n-cpu-moe 8` |

</details>

---

<details open>
<summary><strong>8. Model loading, downloads, and cache</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-m`, `--model FNAME` | Loads a local GGUF model file. | `llama-cli -m model.gguf` |
| `-mu`, `--model-url MODEL_URL` | Downloads a model from a direct URL. | `llama-cli --model-url "https://example.com/model.gguf"` |
| `-dr`, `--docker-repo [repo/]model[:quant]` | Uses a model from a Docker Hub model repository. | `llama-cli -dr gemma3` |
| `-hf`, `-hfr`, `--hf-repo <user>/<model>[:quant]` | Uses a GGUF model from Hugging Face. | `llama-cli -hf ggml-org/gemma-3-1b-it-GGUF:Q4_K_M` |
| `-hff`, `--hf-file FILE` | Picks a specific file inside the Hugging Face repository. | `llama-cli -hf user/model-GGUF -hff model.Q5_K_M.gguf` |
| `-hft`, `--hf-token TOKEN` | Supplies a Hugging Face token for private or gated models. | `llama-cli -hf user/private-GGUF -hft hf_xxx` |
| `--offline` | Uses cached files only and prevents network access. | `llama-cli -hf user/model-GGUF --offline` |

</details>

---

<details>
<summary><strong>9. Metadata overrides, LoRA, and control vectors</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `--override-kv KEY=TYPE:VALUE,...` | Overrides model metadata. Use only when you know exactly what you are changing. | `llama-cli -m model.gguf --override-kv tokenizer.ggml.add_bos_token=bool:false` |
| `--lora FNAME` | Loads a LoRA adapter. | `llama-cli -m model.gguf --lora adapter.gguf` |
| `--lora-scaled FNAME:SCALE,...` | Loads LoRA with a strength value. | `llama-cli -m model.gguf --lora-scaled adapter.gguf:0.7` |
| `--control-vector FNAME` | Adds a control vector. | `llama-cli -m model.gguf --control-vector happy.vec` |
| `--control-vector-scaled FNAME:SCALE,...` | Adds a control vector with a strength value. | `llama-cli -m model.gguf --control-vector-scaled happy.vec:0.5` |
| `--control-vector-layer-range START END` | Applies control vectors only to selected layers. | `llama-cli -m model.gguf --control-vector happy.vec --control-vector-layer-range 8 24` |

</details>

---

<details>
<summary><strong>10. Logging and diagnostics</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `--log-disable` | Turns off logging. | `llama-cli -m model.gguf --log-disable` |
| `--log-file FNAME` | Writes logs to a file. | `llama-cli -m model.gguf --log-file run.log` |
| `--log-colors [on|off|auto]` | Controls colored log output. | `llama-cli -m model.gguf --log-colors off` |
| `-v`, `--verbose`, `--log-verbose` | Prints all log messages. Useful for debugging. | `llama-cli -m model.gguf --verbose` |
| `-lv`, `--verbosity`, `--log-verbosity N` | Sets log detail threshold. | `llama-cli -m model.gguf --log-verbosity 2` |
| `--log-prefix` | Adds prefixes to log messages. | `llama-cli -m model.gguf --log-prefix` |
| `--log-timestamps` | Adds timestamps to log messages. | `llama-cli -m model.gguf --log-timestamps` |

</details>

---

<details open>
<summary><strong>11. Sampling and output style</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `--samplers SAMPLERS` | Chooses the sampler chain and order. Advanced. | `llama-cli -m model.gguf --samplers "top_k;top_p;temperature"` |
| `-s`, `--seed SEED` | Sets the random seed. Same seed can make output more repeatable. | `llama-cli -m model.gguf -s 1234 -p "Tell a joke"` |
| `--sampler-seq`, `--sampling-seq SEQUENCE` | Short form sampler sequence. Advanced shortcut. | `llama-cli -m model.gguf --sampler-seq edskypmxt` |
| `--ignore-eos` | Ignores the end token and keeps generating. | `llama-cli -m model.gguf --ignore-eos` |
| `--temp`, `--temperature N` | Main randomness control. Lower is steadier. Higher is more creative. | `llama-cli -m model.gguf --temp 0.2 -p "Answer precisely"` |
| `--top-k N` | Limits choices to the top N tokens. | `llama-cli -m model.gguf --top-k 40` |
| `--top-p N` | Keeps tokens until their combined probability reaches p. | `llama-cli -m model.gguf --top-p 0.9` |
| `--min-p N` | Removes tokens that are too unlikely compared with the best token. | `llama-cli -m model.gguf --min-p 0.05` |
| `--top-nsigma`, `--top-n-sigma N` | Keeps tokens inside a probability band based on sigma. Advanced sampler. | `llama-cli -m model.gguf --top-n-sigma 1.5` |
| `--xtc-probability N` | Probability of applying XTC sampling. | `llama-cli -m model.gguf --xtc-probability 0.1` |
| `--xtc-threshold N` | Threshold for XTC sampling. | `llama-cli -m model.gguf --xtc-threshold 0.1` |
| `--typical`, `--typical-p N` | Uses locally typical sampling. Often left disabled. | `llama-cli -m model.gguf --typical-p 0.95` |
| `--repeat-last-n N` | Number of recent tokens checked for repetition. | `llama-cli -m model.gguf --repeat-last-n 128` |
| `--repeat-penalty N` | Penalizes repeated tokens. Values above `1` reduce repetition. | `llama-cli -m model.gguf --repeat-penalty 1.1` |
| `--presence-penalty N` | Penalizes tokens that already appeared at least once. | `llama-cli -m model.gguf --presence-penalty 0.2` |
| `--frequency-penalty N` | Penalizes tokens more when they appear more often. | `llama-cli -m model.gguf --frequency-penalty 0.2` |
| `--dry-multiplier N` | Strength of DRY repetition control. | `llama-cli -m model.gguf --dry-multiplier 0.8` |
| `--dry-base N` | Base value for DRY repetition control. | `llama-cli -m model.gguf --dry-base 1.75` |
| `--dry-allowed-length N` | Amount of repeated text allowed before DRY acts. | `llama-cli -m model.gguf --dry-allowed-length 2` |
| `--dry-penalty-last-n N` | How far back DRY looks for repetition. | `llama-cli -m model.gguf --dry-penalty-last-n 4096` |
| `--dry-sequence-breaker STRING` | Text that resets DRY repetition tracking. | `llama-cli -m model.gguf --dry-sequence-breaker "###"` |
| `--adaptive-target N` | Adaptive sampling target probability. Negative values disable it. | `llama-cli -m model.gguf --adaptive-target 0.5` |
| `--adaptive-decay N` | How quickly adaptive sampling changes. | `llama-cli -m model.gguf --adaptive-decay 0.9` |
| `--dynatemp-range N` | Dynamic temperature range. | `llama-cli -m model.gguf --dynatemp-range 0.5` |
| `--dynatemp-exp N` | Shape of dynamic temperature behavior. | `llama-cli -m model.gguf --dynatemp-exp 1` |
| `--mirostat N` | Enables Mirostat sampling. `1` is original, `2` is Mirostat 2.0. | `llama-cli -m model.gguf --mirostat 2` |
| `--mirostat-lr N` | Learning rate for Mirostat. | `llama-cli -m model.gguf --mirostat 2 --mirostat-lr 0.1` |
| `--mirostat-ent N` | Target entropy for Mirostat. Higher means more surprise. | `llama-cli -m model.gguf --mirostat 2 --mirostat-ent 5` |
| `-l`, `--logit-bias TOKEN_ID(+/-)BIAS` | Makes a token more or less likely. Requires token IDs. | `llama-cli -m model.gguf --logit-bias 15043+1` |
| `--grammar GRAMMAR` | Provides a grammar directly to constrain output. | `llama-cli -m model.gguf --grammar 'root ::= "yes" | "no"'` |
| `--grammar-file FNAME` | Loads a grammar file. | `llama-cli -m model.gguf --grammar-file grammars/json.gbnf` |
| `-j`, `--json-schema SCHEMA` | Constrains output to a JSON schema. | `llama-cli -m model.gguf -j '{"type":"object"}'` |
| `-jf`, `--json-schema-file FILE` | Loads a JSON schema file. | `llama-cli -m model.gguf -jf schema.json` |
| `-bs`, `--backend-sampling` | Enables experimental backend sampling. | `llama-cli -m model.gguf --backend-sampling` |

> [!TIP]
> For factual answers, start around `--temp 0.2`. For creative writing, try `--temp 0.8` and `--top-p 0.9`.

</details>

---

<details>
<summary><strong>12. Display and interactive terminal behavior</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `--display-prompt`, `--no-display-prompt` | Shows or hides the prompt when generation starts. | `llama-cli -m model.gguf --no-display-prompt` |
| `-co`, `--color [on|off|auto]` | Controls colored terminal output. | `llama-cli -m model.gguf --color on` |
| `--show-timings`, `--no-show-timings` | Shows or hides speed and timing after a response. | `llama-cli -m model.gguf --no-show-timings` |
| `-r`, `--reverse-prompt PROMPT` | Stops generation when this text appears and returns control to you. | `llama-cli -m model.gguf -r "User:"` |
| `-sp`, `--special` | Prints special tokens instead of hiding them. | `llama-cli -m model.gguf -sp` |
| `-mli`, `--multiline-input` | Allows multi line input more conveniently. | `llama-cli -m model.gguf --multiline-input` |
| `--simple-io` | Uses simpler input and output for limited terminals or subprocess use. | `llama-cli -m model.gguf --simple-io` |
| `--warmup`, `--no-warmup` | Runs or skips a small warmup before real work. | `llama-cli -m model.gguf --no-warmup` |

</details>

---

<details open>
<summary><strong>13. Conversation mode, system prompts, and templates</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-sys`, `--system-prompt PROMPT` | Sets a system instruction. | `llama-cli -m model.gguf -sys "You are concise"` |
| `-sysf`, `--system-prompt-file FNAME` | Reads the system prompt from a file. | `llama-cli -m model.gguf -sysf system.txt` |
| `-cnv`, `--conversation`, `-no-cnv`, `--no-conversation` | Enables or disables chat style conversation mode. | `llama-cli -m model.gguf -cnv` |
| `-st`, `--single-turn` | Runs one chat turn and exits. Useful for scripts. | `llama-cli -m model.gguf -st -p "Explain gravity"` |
| `--chat-template-kwargs STRING` | Passes extra JSON values into the chat template. | `llama-cli -m model.gguf --chat-template-kwargs '{"name":"Sam"}'` |
| `--jinja`, `--no-jinja` | Enables or disables Jinja chat template handling. | `llama-cli -m model.gguf --jinja` |
| `--chat-template JINJA_TEMPLATE` | Picks a built in template or provides a template string. | `llama-cli -m model.gguf --chat-template chatml` |
| `--chat-template-file JINJA_TEMPLATE_FILE` | Loads a custom chat template file. | `llama-cli -m model.gguf --chat-template-file template.jinja` |
| `--skip-chat-parsing`, `--no-skip-chat-parsing` | Uses a simpler parser even when a Jinja template exists. | `llama-cli -m model.gguf --skip-chat-parsing` |

</details>

---

<details>
<summary><strong>14. Reasoning and thinking controls</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `--reasoning-format FORMAT` | Chooses how reasoning tags are handled. Values include `none`, `deepseek`, and `deepseek-legacy`. | `llama-cli -m model.gguf --reasoning-format deepseek` |
| `-rea`, `--reasoning [on|off|auto]` | Turns reasoning on, off, or lets the template decide. | `llama-cli -m model.gguf --reasoning off` |
| `--reasoning-budget N` | Limits thinking tokens. `0` ends thinking immediately. `-1` means unrestricted. | `llama-cli -m model.gguf --reasoning-budget 512` |
| `--reasoning-budget-message MESSAGE` | Message inserted when the thinking budget is exhausted. | `llama-cli -m model.gguf --reasoning-budget 128 --reasoning-budget-message "Now answer."` |

</details>

---

<details>
<summary><strong>15. Multimodal image and audio inputs</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-mm`, `--mmproj FILE` | Path to the multimodal projector file. | `llama-cli -m vision.gguf -mm mmproj.gguf --image cat.jpg` |
| `-mmu`, `--mmproj-url URL` | Downloads a multimodal projector from a URL. | `llama-cli -m vision.gguf --mmproj-url "https://example.com/mmproj.gguf"` |
| `--mmproj-auto`, `--no-mmproj`, `--no-mmproj-auto` | Automatically uses a projector when available, or disables that behavior. | `llama-cli -hf user/vision-GGUF --no-mmproj` |
| `--mmproj-offload`, `--no-mmproj-offload` | Places multimodal projector work on GPU when possible. | `llama-cli -m vision.gguf -mm mmproj.gguf --mmproj-offload` |
| `--image`, `--audio FILE` | Provides image or audio files to a multimodal model. | `llama-cli -m vision.gguf -mm mmproj.gguf --image image.jpg` |
| `--image-min-tokens N` | Minimum token budget per image for dynamic resolution vision models. | `llama-cli -m vision.gguf --image image.jpg --image-min-tokens 256` |
| `--image-max-tokens N` | Maximum token budget per image for dynamic resolution vision models. | `llama-cli -m vision.gguf --image image.jpg --image-max-tokens 1024` |

</details>

---

<details>
<summary><strong>16. Context checkpoints and prompt cache RAM</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-ctxcp`, `--ctx-checkpoints`, `--swa-checkpoints N` | Maximum number of context checkpoints per slot. Helps reuse or shift context. | `llama-cli -m model.gguf --ctx-checkpoints 32` |
| `-cpent`, `--checkpoint-every-n-tokens N` | Creates a checkpoint every N tokens during prompt processing. | `llama-cli -m model.gguf --checkpoint-every-n-tokens 4096` |
| `-cram`, `--cache-ram N` | Maximum cache RAM in MiB. `0` disables it and `-1` means no limit. | `llama-cli -m model.gguf --cache-ram 4096` |
| `--context-shift`, `--no-context-shift` | Shifts context during endless generation rather than stopping when context fills. | `llama-cli -m model.gguf --context-shift -n -1` |

</details>

---

<details>
<summary><strong>17. Speculative decoding and draft models</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-md`, `--model-draft FNAME` | Draft model path for speculative decoding. | `llama-cli -m main.gguf -md draft.gguf` |
| `--draft`, `--draft-n`, `--draft-max N` | Maximum number of draft tokens proposed at a time. | `llama-cli -m main.gguf -md draft.gguf --draft-max 16` |
| `--draft-min`, `--draft-n-min N` | Minimum number of draft tokens to use. | `llama-cli -m main.gguf -md draft.gguf --draft-min 4` |
| `--draft-p-min P` | Minimum probability threshold for draft token acceptance. | `llama-cli -m main.gguf -md draft.gguf --draft-p-min 0.75` |
| `-cd`, `--ctx-size-draft N` | Context size for the draft model. | `llama-cli -m main.gguf -md draft.gguf -cd 4096` |
| `-devd`, `--device-draft <dev1,dev2,...>` | Devices to use for draft model offload. | `llama-cli -m main.gguf -md draft.gguf --device-draft CUDA0` |
| `-ngld`, `--gpu-layers-draft`, `--n-gpu-layers-draft N` | Number of draft model layers to put in GPU memory. | `llama-cli -m main.gguf -md draft.gguf -ngld all` |
| `-ctkd`, `--cache-type-k-draft TYPE` | K cache data type for the draft model. | `llama-cli -m main.gguf -md draft.gguf -ctkd q8_0` |
| `-ctvd`, `--cache-type-v-draft TYPE` | V cache data type for the draft model. | `llama-cli -m main.gguf -md draft.gguf -ctvd q8_0` |
| `-otd`, `--override-tensor-draft <pattern>=<buffer>,...` | Overrides tensor placement for the draft model. | `llama-cli -m main.gguf -md draft.gguf -otd blk.0.*=CPU` |
| `-cmoed`, `--cpu-moe-draft` | Keeps all draft model MoE weights on CPU. | `llama-cli -m main.gguf -md draft-moe.gguf --cpu-moe-draft` |
| `-ncmoed`, `--n-cpu-moe-draft N` | Keeps first N draft model MoE layers on CPU. | `llama-cli -m main.gguf -md draft-moe.gguf --n-cpu-moe-draft 4` |
| `-hfd`, `-hfrd`, `--hf-repo-draft <user>/<model>[:quant]` | Pulls the draft model from Hugging Face. | `llama-cli -hf user/main-GGUF --hf-repo-draft user/draft-GGUF` |
| `--spec-replace TARGET DRAFT` | Replaces strings between target and draft models if their token text differs. | `llama-cli -m main.gguf -md draft.gguf --spec-replace "▁" " "` |

</details>

---

<details>
<summary><strong>18. Vocoder model options</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `-hfv`, `-hfrv`, `--hf-repo-v <user>/<model>[:quant]` | Hugging Face repository for the vocoder model. | `llama-cli -m model.gguf --hf-repo-v user/vocoder-GGUF` |
| `-hffv`, `--hf-file-v FILE` | Specific vocoder file inside the repository. | `llama-cli -m model.gguf --hf-repo-v user/vocoder-GGUF --hf-file-v vocoder.gguf` |

</details>

---

<details>
<summary><strong>19. Built in model shortcuts</strong></summary>

| Argument | What it does | Example |
|---|---|---|
| `--gpt-oss-20b-default` | Uses the default GPT OSS 20B setup. | `llama-cli --gpt-oss-20b-default` |
| `--gpt-oss-120b-default` | Uses the default GPT OSS 120B setup. | `llama-cli --gpt-oss-120b-default` |
| `--vision-gemma-4b-default` | Uses the default Gemma 3 4B vision setup. | `llama-cli --vision-gemma-4b-default --image photo.jpg` |
| `--vision-gemma-12b-default` | Uses the default Gemma 3 12B vision setup. | `llama-cli --vision-gemma-12b-default --image photo.jpg` |

</details>

---

## Recommended starter profiles

### Reliable answers

Use this when you want calm, repeatable responses.

```bash
llama-cli -m model.gguf -p "Your question here" -n 300 --temp 0.2 --top-p 0.9
```

### Creative writing

Use this when you want more variety and voice.

```bash
llama-cli -m model.gguf -p "Write a cozy sci fi scene" -n 600 --temp 0.8 --top-p 0.95
```

### GPU first

Use this when you want to maximize device acceleration.

```bash
llama-cli -m model.gguf -ngl all -fa auto --show-timings
```

### Long context reading

Use this when you paste or load a large document.

```bash
llama-cli -m model.gguf -c 8192 -f notes.txt -n 400 --temp 0.3
```

---

## Troubleshooting

| Problem | Try this first |
|---|---|
| Out of memory | Lower `-ngl`, lower `-c`, lower `-b`, or lower `-ub`. |
| Slow prompt processing | Increase `-tb`, tune `-b`, or enable GPU offload with `-ngl`. |
| Slow generation | Tune `-t`, use more GPU layers with `-ngl`, or try `-fa auto`. |
| Repetitive output | Increase `--repeat-penalty` or try DRY settings. |
| Too random | Lower `--temp` and `--top-p`. |
| Too boring | Raise `--temp` slightly. |
| Bad chat formatting | Try `-cnv`, `--chat-template`, or `--verbose-prompt`. |
| Need valid JSON | Use `-j` or `-jf`. |
| Need to inspect hardware | Run `llama-cli --list-devices`. |

---

## Final sanity check

Before sharing a command with a team, confirm these five things:

1. The model path or Hugging Face repository is correct.
2. The context size fits your memory budget.
3. The output length is capped with `-n` for scripted runs.
4. The sampling settings match the task.
5. The command works once with `--show-timings` so you can see speed and memory behavior.

```bash
llama-cli --help
```

Use the built in help output as the source of truth for the exact build you have installed.
