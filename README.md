# halfstep — live demo

A 30M-parameter language model whose body weights are ternary (−1, 0, +1), training and running in a
single WebAssembly kernel. Open the page and it starts writing TinyStories prose on its own: one click,
no server, no install, no network calls after load.

- **29,639,680 parameters**, 2-bit codes with one fp32 scale per row
- **10.49 MiB** of weights, embedded in the page along with the 30 KB kernel and the tokenizer
- **~90 tokens/second** for generation on one CPU thread (measured in headless Chrome on a Xeon),
  ~5.5 G-MAC/s; prefill of an 8-token prompt takes ~64 ms
- held-out loss of the shipped model: **1.49 nats** (perplexity 4.43) on TinyStories
- logits from the WebAssembly kernel match the PyTorch reference to 8.6e-6

The point of the demo is that the quantization is not a packaging trick bolted onto a float model: the
weights *are* ternary, one trit per weight plus a scale, and the arithmetic that runs in your browser is
exactly the arithmetic that was trained.

The laboratory behind it — the training code, the measurements, and the closed-form laws the project
derived for every lever of the stack — is in a private repository for now. This page is generated from
it by `python -m wasm.bundle_page`.

Code: MIT. Text and numbers: CC BY 4.0.
