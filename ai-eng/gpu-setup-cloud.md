# GPU Setup and Cloud
At the beginning of the course, CPU is enough.
Once start training CNNs, transformers, or LLMs <- need GPU acceletation.
**can use:** locl GPU, cloud GPU, Google Colab

**VRAM** -> Video RAM refer to the RAM in the GPU. It was processing the video, but with control and programming, it can processing the AI training purpose.

**Local Nvidia GPU:** running CUDA by installing PyTorch

**Google Colab:** using the google colab to run their free tier GPU
It is cloud GPU service that running like jupyter notebook.

**Cloud GPU:** ->Lambda, RunPod, Vast.ai
Those are the cloud service that provide machine with GPU.

![Google Colab CPU vs GPU runtime](./img/google_colab.png)

**GPU** operations are asynchronous -> Python returns immediately while the GPU is still computing. synchronize() blocks until all GPU operations finish, giving accurate timing.

Therefore, `torch.cuda.synchronize()` -> this line block (make Python wait) until every GPU operation that was already launched has fully finished.

Python does not wait for the GPU to finish the calculation. It immediately continues to the next line while the GPU is still working in the background -> asynchronous

**fp16 rule of thumb** (half precision) = 2 bytes per parameters. A quick way to estimate how many parameters a model can fit in the GPU's memory.

**fp32** (normal float) = 4 bytes per parameters

**Ex:**

Colab T4 = 16GB VRAM

16 GB = 1e9 bytes (1,000,000,000) * 16 = 16,000,000,000
16,000,000,000 / 2 (half precision) = 8,000,000,000

If VRAM = 24 GB
24,000,000,000 / 2 = 12,000,000,000

**CUDA** <- GPU programming: NVIDIA's parallel computing platform that lets you run code on the GPU

**VRAM** <- GPU Memory: Video RAM on the GPU, separate from system RAM. Limits model size,

**fp16** <- Half precision: 16-bit floating point, uses half the memory of fp32 which minimal accuracy loss 

8bits one byte. so floating point 16 = 2 x 8bits. There is 2bytes, for one floating point.

**Tensor Core** <- Fast matrix hardware: Specialized GPU cores for matrix multiplication, 4-8x faster than regular cores

