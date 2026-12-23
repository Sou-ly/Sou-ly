# Souleyman Boudouh

Amazon · ex-AMD · EPFL

I work on ML performance and hardware–software co-design. My research focuses on how few bits we can use to store a language model. I write GPU kernels to make those smaller models run faster.

[Website](https://sou-ly.github.io/) · [Papers](https://sou-ly.github.io/#papers) · [Project portfolio](https://sou-ly.github.io/portfolio/) · [Résumé](https://sou-ly.github.io/assets/souleyman-boudouh.pdf) · [LinkedIn](https://linkedin.com/in/souleyman-boudouh-8903b8235)

### GPU kernels and quantization

- **[llama.cpp](https://github.com/ggml-org/llama.cpp/pull/28069)** · Up to 18× faster 2D convolution on Apple M5. I rewrote the Metal kernel to assemble small tiles in shared memory. A [Hugging Face engineer](https://github.com/ggml-org/llama.cpp/pull/28069#pullrequestreview-5935191175) later [used it in his audio projects](https://github.com/ggml-org/llama.cpp/pull/28069#issuecomment-6944376119).
- **[QUOTA](https://github.com/Sou-ly/QUOTA)** · At 2.2 bits per weight, we recovered a median of 78% of the zero-shot accuracy lost going from 3 to 2 bits across five Qwen3 models and four quantizers. We learned which output channels needed more precision by matching the full-precision model’s next-token distribution. [AAAI 2027 paper with AMD](https://sou-ly.github.io/papers/quota/) · [CUDA benchmarks](https://github.com/Sou-ly/QUOTA/tree/main/kernels)

### Compilers and robotics

- **[VLIW scheduler](https://github.com/Sou-ly/VLIW-scheduler)** · A Rust compiler backend that schedules up to five instructions per cycle and overlaps loop iterations using software pipelining.
- **[OpenRAVE](https://github.com/rdiankov/openrave/pull/1584)** · I added a flag that tells a robot packing planner when a container’s base can’t support a load.
