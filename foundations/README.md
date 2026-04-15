# Foundations

Core deep learning concepts implemented from scratch in PyTorch. Each subdirectory builds on the previous one.

## Order

1. **`micrograd/`** - A tiny scalar autograd engine. Backprop demystified.
2. **`mlp/`** - Multi-layer perceptron on MNIST, written without `nn.Sequential`.
3. **`cnn/`** - Convolutions, pooling, batchnorm. From-scratch CNN on CIFAR-10.
4. **`resnet/`** - ResNet-18. Residual connections, why they work.
5. **`transformer/`** - Attention from scratch, then a full Transformer encoder.
6. **`vit/`** - Vision Transformer. Patches, positional encoding, classification.

## Principle

Implement once without abstractions. Then implement again using the right abstractions. The gap between the two is where understanding lives.
