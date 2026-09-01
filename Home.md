This deobfuscator has been tested on [the following set of samples](https://github.com/hasherezade/jsceal_datasets/tree/main/samples).

Related research: [Breaking the Seal: Static Deobfuscation of JSCeal’s Compiled V8 Bytecode ](https://research.checkpoint.com/2026/breaking-the-seal-static-deobfuscation-of-jsceals-compiled-v8-bytecode/)

# Demos - see it in action

## Demo 1: Deobfuscation before & after

> [!TIP]
> **Q**: Can an enormous obfuscated V8 payload actually be transformed automatically into analyzable code?
>
> *Yes - and here is the before, the one-minute run, the recovered strings, and the after.*

After [decompiling the file](https://github.com/hasherezade/jsc_deobfuscator#3-decompile-the-disassembly-with-view8) with View8, deobfuscate it with [`deobf_all.py`](https://github.com/hasherezade/jsc_deobfuscator/blob/main/deobf_all.py).

Example:

```bash
~/jsc_deobfuscator/deobf_all.py --inp decompiled/6e023b9b3097a2dba311cb06a91fe259.dec.pkl --out deobfuscated/6e023b9b3097a2dba311cb06a91fe259.deobf.pkl 
```

[![demo1 at asciicast](https://raw.githubusercontent.com/wiki/hasherezade/jsc_deobfuscator/img/demo1.gif)](https://asciinema.org/a/zSeF2tMKXhAMUu78)

+  Demo function [before](https://github.com/hasherezade/jsceal_datasets/blob/main/6e023/ai_labels/session1/func_unknown_0x10000338f/func_before.txt)
+  Demo function [after](https://github.com/hasherezade/jsceal_datasets/blob/main/6e023/ai_labels/session1/func_unknown_0x10000338f/func_after.txt)


## Demo 2: Labeling functions with LLM


> [!TIP]
> **Q**: Once the structural noise is gone, can we make a large anonymous program navigable without manually naming thousands of functions?
>
> *Yes - watch semantic information propagate from the leaves until the high-level architecture starts naming itself.*


Label functions with LLM, using as an input the deobfuscated file. Example:
```
$ ~/jsc_deobfuscator/deobf_ai.py --inp deobfuscated/6e023b9b3097a2dba311cb06a91fe259.deobf.pkl --out ai_deobf/6e023b9b3097a2dba311cb06a91fe259.openai_basic.pkl --llm_backend openai
```
By default it runs in the basic mode, and only the functions called directly from the root are relabeled. For deeper renaming, use `--greedy`.

[![demo2 at asciicast](https://raw.githubusercontent.com/wiki/hasherezade/jsc_deobfuscator/img/demo2.gif)](https://asciinema.org/a/WVj2w6kaQsZx3EpE)

+  Demo function [relabeled by LLM, *basic* mode](https://github.com/hasherezade/jsceal_datasets/blob/main/6e023/ai_labels/session1/func_unknown_0x10000338f/func_labeled_basic_mode.txt)
+ Demo function [relabeled by LLM, *greedy* mode](https://github.com/hasherezade/jsceal_datasets/blob/main/6e023/ai_labels/session1/func_unknown_0x10000338f/func_labeled_greedy_mode.txt)

## Describing functions with LLM

After relabeling the file with LLM, find the function of your interest in the generated CSV. Example:

```bash
$ cat deobfuscated/6e023b9b3097a2dba311cb06a91fe259.deobf.renamed_funcs.basic.gpt-5.4-mini.csv | grep func_unknown_0x10000338f
func_unknown_0x10000338f,func_proxy_0x10000338f
```
As you can see it has been relabeled to `func_proxy_0x10000338f`.

Run the script on the selected function, using the relabled picke as the input:

```bash
$ ~/jsc_deobfuscator/deobf_ai.py --inp ai_deobf/6e023b9b3097a2dba311cb06a91fe259.basic_openai.pkl --func func_proxy_0x10000338f

```

+  Demo function [described by LLM](https://github.com/hasherezade/jsceal_datasets/blob/main/6e023/ai_labels/session1/func_unknown_0x10000338f/llm_report_openai.md)