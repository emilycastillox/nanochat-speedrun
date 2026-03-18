# nanochat training report

Generated: 2026-03-18 20:37:18

## Environment

### Git Information
- Branch: master
- Commit: 5019acc (clean)
- Message: fix scaling laws scripts after the bigram embeddings were removed

### Hardware
- Platform: Linux
- CPUs: 64 cores (128 logical)
- Memory: 1574.8 GB
- GPUs: 8x NVIDIA H200
- GPU Memory: 1118.4 GB total
- CUDA Version: 12.8
- Hourly Rate: $16.00/hour

### Software
- Python: 3.10.20
- PyTorch: 2.9.1+cu128


### Bloat
- Characters: 533,791
- Lines: 11,738
- Files: 47
- Tokens (approx): 133,447
- Dependencies (uv.lock lines): 3,618

Run started: 2026-03-18 20:37:18

---

## Tokenizer training
timestamp: 2026-03-18 20:38:38

- max_chars: 2,000,000,000
- doc_cap: 10,000
- vocab_size: 32,768
- train_time: 69.4849
- num_special_tokens: 9
- token_bytes_min: 1
- token_bytes_max: 32
- token_bytes_mean: 6.5821
- token_bytes_std: 2.8129


## Tokenizer evaluation
timestamp: 2026-03-18 20:38:49

### Comparison with GPT-2

| Text Type | Bytes | GPT-2 Tokens | GPT-2 Ratio | Ours Tokens | Ours Ratio | Relative Diff % |
|-----------|-------|--------------|--------------|-------------|------------|-----------------|
| news | 1819 | 404 | 4.50 | 405 | 4.49 | -0.2% |
| korean | 893 | 745 | 1.20 | 741 | 1.21 | +0.5% |
| code | 1259 | 576 | 2.19 | 396 | 3.18 | +31.2% |
| math | 1834 | 936 | 1.96 | 911 | 2.01 | +2.7% |
| science | 1112 | 260 | 4.28 | 247 | 4.50 | +5.0% |
| fwe-train | 2948778 | 631304 | 4.67 | 622511 | 4.74 | +1.4% |
| fwe-val | 3024593 | 653067 | 4.63 | 644939 | 4.69 | +1.2% |

### Comparison with GPT-4

| Text Type | Bytes | GPT-4 Tokens | GPT-4 Ratio | Ours Tokens | Ours Ratio | Relative Diff % |
|-----------|-------|--------------|--------------|-------------|------------|-----------------|
| news | 1819 | 387 | 4.70 | 405 | 4.49 | -4.7% |
| korean | 893 | 364 | 2.45 | 741 | 1.21 | -103.6% |
| code | 1259 | 309 | 4.07 | 396 | 3.18 | -28.2% |
| math | 1834 | 832 | 2.20 | 911 | 2.01 | -9.5% |
| science | 1112 | 249 | 4.47 | 247 | 4.50 | +0.8% |
| fwe-train | 2948778 | 611619 | 4.82 | 622511 | 4.74 | -1.8% |
| fwe-val | 3024593 | 631183 | 4.79 | 644939 | 4.69 | -2.2% |


## Base model training
timestamp: 2026-03-18 22:23:35

- run: dummy
- device_type: 
- fp8: True
- fp8_recipe: tensorwise
- depth: 24
- aspect_ratio: 64
- head_dim: 128
- max_seq_len: 2048
- window_pattern: SSSL
- num_iterations: -1
- target_flops: -1.0000
- target_param_data_ratio: 8.0000
- device_batch_size: 16
- total_batch_size: -1
- embedding_lr: 0.3000
- unembedding_lr: 0.0080
- weight_decay: 0.2800
- matrix_lr: 0.0200
- scalar_lr: 0.5000
- warmup_steps: 40
- warmdown_ratio: 0.6500
- final_lr_frac: 0.0500
- resume_from_step: -1
- eval_every: 250
- eval_tokens: 41,943,040
- core_metric_every: 2000
- core_metric_max_per_task: 500
- sample_every: 2000
- save_every: -1
- model_tag: None
- Number of parameters: 1,384,122,122
- Number of FLOPs per token: 4.775225e+09
- Calculated number of iterations: 5568
- Number of training tokens: 5,838,471,168
- Tokens : Scaling params ratio: 8.0000
- DDP world size: 8
- warmup_steps: 40
- warmdown_ratio: 0.6500
- final_lr_frac: 0.0500
- Minimum validation bpb: 0.7180
- Final validation bpb: 0.7180
- CORE metric estimate: 0.2663
- MFU %: 62.98%
- Total training flops: 2.788002e+19
- Total training time: 93.25m
- Peak memory usage: 52743.44MiB


## Base model evaluation
timestamp: 2026-03-18 22:28:57

- model: base_model (step 5568)
- CORE metric: 0.2622
- train bpb: 0.7173
- val bpb: 0.7153
- hellaswag_zeroshot: 0.3995
- jeopardy: 0.0779
- bigbench_qa_wikidata: 0.4646
- arc_easy: 0.5948
- arc_challenge: 0.2105
- copa: 0.2800
- commonsense_qa: 0.0786
- piqa: 0.5136
- openbook_qa: 0.1973
- lambada_openai: 0.4221
- hellaswag: 0.4021
- winograd: 0.3333
- winogrande: 0.1223
- bigbench_dyck_languages: 0.1520
- agi_eval_lsat_ar: 0.1033
- bigbench_cs_algorithms: 0.4295
- bigbench_operators: 0.1857
- bigbench_repeat_copy_logic: 0.0312
- squad: 0.4392
- coqa: 0.3092
- boolq: -0.1476
- bigbench_language_identification: 0.1697
- sample 0: <|bos|>The capital of France is Paris, the capital of France is Paris, the capital of France is Paris,
- sample 1: <|bos|>The chemical symbol of gold is Au. It is a transition metal and is a member of the group 11
- sample 2: <|bos|>If yesterday was Friday, then tomorrow will be Saturday. If yesterday was Monday, then tomorrow will be Tuesday. If yesterday was
- sample 3: <|bos|>The opposite of hot is cold. The opposite of cold is hot. The opposite of hot is cold.
- sample 4: <|bos|>The planets of the solar system are: Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, Ne
- sample 5: <|bos|>My favorite color is blue. I love the color blue. I love the color blue. I love
- sample 6: <|bos|>If 5*x + 3 = 13, then x is a multiple of 5. If 5*x + 3 = 
- unconditioned 0: <|bos|>JRP Motor Blog

All About Wireless, Unicomp, and Mini-UPS Ground Fault Protection - By Pam and Sarah

If your customers leave you during a fault or a power loss crisis, you've got to ask what they're doing. The most typical response is, "Don't worry about him." Some people don't care, but others are going to worry and they will be signed off on if I hold the idea that wireless, unicomp, or mini-USB UPS is the answer.

In an earlier article "How to Avoid Electric Failures in the Power Business – Part II: RCDs,"
- unconditioned 1: <|bos|>Add Inline Editor text as part of the JPanel after you add the JPanel to your JPanel content. This is a helpful feature when you are joining a JPanel from another SCP.
When you purchase a 10k SCP ticket you can select which JPanel you want to purchase from before getting started. Also notice you can add JPanel headings to JPanel IDs and inside Jany delete empty JPanels. This allows you to have multiple locations to delete your empty JPanels and mods as changes.
When adding a JPanel to your JPanel content
- unconditioned 2: <|bos|>They say learning by doing is a good teacher and a terrified host walks around a paved road during a dinosaur hunting trip with hope that he will see a giant Rex and not the dinosaurs themselves.

But, as it turns out, he actually saw three dinosaurs in the process of tumbling into the road and die after taking that first look.

And the only message on the road warning to people was, "Watch your Step."

Use the lesson

It's often the case that when someone encounters a dinosaur, they think to look out the window and attempt to spot one. But this GPS-hunting family was proved wrong by seeing dozens of
- unconditioned 3: <|bos|>Testimonials
Here are some snapshots of valuable feedback from our satisfied customers who fought along with us on this project. Be it a truck or a car or a screen recording, they are worth a thousand words!
The scripted voice overs were spot on! I didn't realize this was another project similar so I cussed when Ellies came and blinked at Misha, Jimi, Nicki, Benton, Ricko, Vincent, Dikno and Famas as 3rd times, because why wouldn't they blink. My naked guess however is that if left undressed that they would.
The scripted voice
- unconditioned 4: <|bos|>Explain the difference between safe and unsafe electricity practices (for ex. dry electricshocks, wet electricshocks, sparks, direct contact)
1. When using a motor how do you safely change the direction of the motor without any electricshock!!! some time something gets inside and the
engine is hot....remember no one is shooting at you if you don't turn it off when you are changing the direction.
2. When attending a baseball game when there is a wet ball the play gets your glove wet...what steps are you suppose to go take
to change the scenario? What type of contact is it?
3. When
- unconditioned 5: <|bos|>What is Pendulum Clock. A household pendulum clock does an effect well. However, they often lack the luxury of pause capabilities and instead just slap a hand that translates to minutes, seconds or even hours. Humous escape clocks like the Fat Devil Paris Clock offer stop, pause, and skip functions; major pendulum clocks have modes like three pays and time pad to aid in automation of repeating operations and extractions; solid gear clocks may benefit though. Musical apps abound for pebble clocks but they generally have one-syllable numbers which may not correspond well to the behavior of the clock. Thankfully, I can make
- unconditioned 6: <|bos|>How-Change-Process Of Recycling Plastic Plates In Bangladesh

According to the Plastic Waste Management Board of Experts (WME) 7.8 million tonnes of plastic waste is emerging each year which becomes harmful to the life as plastic is non biodegradable and largely found in plastic particularly harmful to the aquatic ecosystem.

In order to curb this plastic waste men Powerhouse Water Management Company (PWM) has been working hard to transform plastic wastes collected from various places into aefficient water management system by utilizing plastic plates and converting them into a sustainable package for significant change.

Among the efforts that has been implemented by PWM company to curb plastic waste
- unconditioned 7: <|bos|>Carbon: Why Do I Smell So Much Of It… Abroad?!

Land is full of carbon no matter if you are in the street or the equator, heaps of the building blocks are present to produce all things around us today.

Beautiful organic molecules are woven from these 4 and they are the bottom of every form of life on the planet: fibre (stringy cells, ray, channel, hair), thread, fibrous-inorganic foods, tension, organic liquids, organic liquid food, glucose, fat, protein, lactate, bricks, sanitary waste, devious soil, trees, cola, pots, cotton


## Chat evaluation sft
timestamp: 2026-03-18 22:52:32

- source: sft
- task_name: None
- temperature: 0.0000
- max_new_tokens: 512
- num_samples: 1
- top_k: 50
- batch_size: 8
- model_tag: None
- step: None
- max_problems: None
- device_type: 
- ARC-Easy: 0.6301
- ARC-Challenge: 0.5307
- MMLU: 0.3701
- GSM8K: 0.0834
- HumanEval: 0.0793
- SpellingBee: 1.0000
- ChatCORE metric: 0.3673


## Summary

- Characters: 533,791
- Lines: 11,738
- Files: 47
- Tokens (approx): 133,447
- Dependencies (uv.lock lines): 3,618

| Metric          | BASE     | SFT      | RL       |
|-----------------|----------|----------|----------|
| CORE            | 0.2622   | -        | -        |
| ARC-Challenge   | -        | 0.5307   | -        |
| ARC-Easy        | -        | 0.6301   | -        |
| GSM8K           | -        | 0.0834   | -        |
| HumanEval       | -        | 0.0793   | -        |
| MMLU            | -        | 0.3701   | -        |
| ChatCORE        | -        | 0.3673   | -        |

Total wall clock time: 2h15m
