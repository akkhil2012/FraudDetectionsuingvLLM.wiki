TO DO:

On your Mac (CPU / M3):
Develop the client (Python, FastAPI, Streamlit)
Use Ollama / LM Studio for quick local experimentation
Keep your code using an OpenAI-compatible API, so backend is swappable

3. Where to get GPUs for vLLM (practical options)

Since you’re on a Mac M3 (and JPMC infra is separate / governed), easiest is rented GPU:
General cloud (pay-as-you-go; good for experiments):
AWS: g5 (A10G), g6 (L4), p4 (A100), p5 (H100)
Azure: NC (A10), ND (A100/H100)
GCP: A2 (A100), G2 (L4), A3 (H100)
GPU rental platforms (cheaper, more flexible; good for PoCs, hack projects):
RunPod, Lambda Cloud, Vast.ai, Paperspace, etc.
Look for machines with A100 40/80GB, L40S, 4090, A5000.
When you pick a machine, check:
CUDA-capable NVIDIA GPU
VRAM ≥ 16GB for 7B models
At least 50–100 GB disk for model weights + logs
RAM ≥ 32GB for comfort
