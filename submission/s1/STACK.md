# S1 stack

S1 is intended to run on a CUDA/ROCm GPU with PyTorch and torchvision. The laptop is used only for S2/S3. The authoritative environment fingerprint belongs in `results/env.json`; no GPU measurement is claimed until `python run.py check env` and a real benchmark have been run on the student GPU.

The pipeline is a ResNet-18 over resized CIFAR parcel crops. Its stages are input decode/resize/normalization, host-to-device transfer, forward/backward compute, and optimizer update. `results/s1.json` is the hand-off to the sizing calculation.
