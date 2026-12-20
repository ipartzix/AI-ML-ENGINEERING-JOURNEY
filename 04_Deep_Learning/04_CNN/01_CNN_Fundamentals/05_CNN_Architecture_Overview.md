# CNN Architecture Overview

## 1. Introduction

A Convolutional Neural Network (CNN) consists of multiple layers arranged to process input data and learn useful features.

A typical CNN architecture transforms raw image pixels into increasingly meaningful feature representations and uses those representations to make predictions.

The overall process can be divided into two major stages:

1. **Feature Extraction:** Learns meaningful visual patterns from the input image.
2. **Classification:** Uses the extracted features to predict the image category.

A simplified CNN architecture looks like this:

```text
Input Image
     |
     v
Convolutional Layer
     |
     v
Activation Function
     |
     v
Pooling Layer
     |
     v
Convolutional Layer
     |
     v
Activation Function
     |
     v
Pooling Layer
     |
     v
Flatten / Global Average Pooling
     |
     v
Fully Connected Layer
     |
     v
Output Layer
     |
     v
Prediction
```

This is a conceptual architecture. Actual CNN architectures may use different layer arrangements, residual connections, normalization layers, and other components.

---

## 2. Two Main Stages of CNN Architecture

### 2.1 Feature Extraction

Feature extraction is the process of learning useful visual information from an input image.

The feature extraction stage commonly contains:

- Convolutional layers
- Activation functions
- Pooling layers
- Normalization layers (in some architectures)

Its purpose is to transform raw image data into meaningful feature representations.

For example, in plant disease classification, a CNN may learn visual patterns related to:

- Leaf edges
- Spots
- Color variations
- Textures
- Irregular regions
- Disease-related patterns

### 2.2 Classification

Classification uses the extracted features to determine the category of an input image.

It commonly contains:

- Flattening or global average pooling
- Fully connected layers or another classification head
- Output layer

For example, a plant disease classification model may predict:

- Healthy
- Early blight
- Late blight
- Leaf mold

The exact classes depend on the dataset and training objective.

---

## 3. Understanding Feature Maps

### 3.1 What Is a Feature Map?

A feature map is the output produced by a convolutional filter or feature-processing operation.

It represents the responses of a learned filter to different spatial locations in the input.

For example, a filter may learn to respond strongly to:

- Vertical edges
- Horizontal edges
- Diagonal edges
- Textures
- Other visual patterns

The resulting feature map contains numerical responses indicating where and how strongly the learned pattern is detected.

### 3.2 How Is a Feature Map Generated?

A simplified process:

1. Provide an image as input.
2. Apply a learnable convolutional filter.
3. Calculate responses at different spatial locations.
4. Produce a feature map.
5. Apply an activation function if included in the architecture.

Example:

```text
Input Image
     |
     v
Convolution Filter
     |
     v
Feature Map
```

### 3.3 Multiple Feature Maps

A convolutional layer generally contains multiple filters.

Each filter can learn a different pattern.

For example:

```text
                 Input Image
                      |
                      v
              Convolutional Layer
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Filter 1    Filter 2    Filter 3
          |           |           |
          v           v           v
      Feature     Feature     Feature
       Map 1       Map 2       Map 3
```

If a convolutional layer contains 32 filters, it generally produces 32 output channels, assuming each filter produces one output channel.

### 3.4 Feature Map Dimensions

The dimensions of a feature map depend on:

- Input height and width
- Kernel size
- Padding
- Stride
- Dilation

For a standard convolution, the output height and width are:

\[
H_{out} =
\left\lfloor
\frac{H_{in}+2P-D(K-1)-1}{S}+1
\right\rfloor
\]

\[
W_{out} =
\left\lfloor
\frac{W_{in}+2P-D(K-1)-1}{S}+1
\right\rfloor
\]

Where:

- \(H_{in}\) = Input height
- \(W_{in}\) = Input width
- \(P\) = Padding
- \(K\) = Kernel size (for the corresponding dimension)
- \(S\) = Stride
- \(D\) = Dilation

For a convolution with equal height and width kernel sizes, these parameters are applied to both spatial dimensions.

The detailed mathematics will be covered in the `02_Convolution` and `03_Padding_Stride` folders.

---

## 4. Overview of CNN Layers

### 4.1 Input Layer

The input layer receives image data in numerical form.

For example, a color image may have dimensions:

\[
224 \times 224 \times 3
\]

In PyTorch, a batch of such images is commonly represented as:

\[
N \times 3 \times 224 \times 224
\]

Where \(N\) is the batch size.

The input must be preprocessed according to the model's expected format.

### 4.2 Convolutional Layer

The convolutional layer is one of the central components of a CNN.

It applies learnable filters to input data to extract spatial features.

Commonly learned patterns include:

- Edges
- Lines
- Corners
- Textures
- Shapes

A convolutional layer can increase the number of feature channels while changing or preserving spatial dimensions.

### 4.3 Activation Function

An activation function introduces non-linearity into the network.

Without non-linear activation functions, stacking ordinary linear operations would still produce an overall linear transformation.

A commonly used activation function is ReLU.

\[
ReLU(x) = \max(0,x)
\]

Example:

| Input | ReLU output |
|---:|---:|
| -5 | 0 |
| -2 | 0 |
| 0 | 0 |
| 3 | 3 |
| 8 | 8 |

ReLU allows the network to learn more complex relationships.

### 4.4 Pooling Layer

A pooling layer reduces the spatial dimensions of feature maps.

Common pooling operations include:

- Max Pooling
- Average Pooling

Max pooling selects the maximum value within a local region.

Average pooling calculates the average value within a local region.

Pooling can reduce spatial computation and provide some tolerance to small spatial changes.

### 4.5 Flatten Layer

Flattening converts a multidimensional feature representation into a one-dimensional vector for each sample.

For example:

```text
Before Flattening:
[32, 7, 7]

After Flattening:
[1568]
```

Because:

\[
32 \times 7 \times 7 = 1568
\]

In PyTorch, `nn.Flatten()` normally preserves the batch dimension while flattening the remaining dimensions.

### 4.6 Fully Connected Layer

A fully connected layer connects each output neuron to all input features.

It learns relationships between the extracted features and the target classes.

It is commonly used in the classification head of traditional CNN architectures.

### 4.7 Output Layer

The output layer produces the final model predictions.

For a classification problem with 4 classes, the output layer may contain 4 neurons.

The output values are commonly interpreted using a suitable activation or probability transformation.

For mutually exclusive multiclass classification, softmax is commonly used.

\[
P(y=i|x) =
\frac{e^{z_i}}
{\sum_{j=1}^{C}e^{z_j}}
\]

Where:

- \(z_i\) = Logit for class \(i\)
- \(C\) = Number of classes
- \(P(y=i|x)\) = Predicted probability of class \(i\)

During PyTorch training with `nn.CrossEntropyLoss`, provide raw logits rather than applying softmax before the loss function.

---

## 5. Complete CNN Data Flow

Consider a CNN that classifies RGB images into 10 categories.

Input:

\[
N \times 3 \times 224 \times 224
\]

A simplified architecture may process the data as follows:

| Stage | Operation | Output shape |
|---|---|---|
| Input | RGB image batch | (N, 3, 224, 224) |
| Convolution 1 | 16 filters, 3 × 3, padding 1 | (N, 16, 224, 224) |
| ReLU | Activation | (N, 16, 224, 224) |
| Max Pooling | 2 × 2, stride 2 | (N, 16, 112, 112) |
| Convolution 2 | 32 filters, 3 × 3, padding 1 | (N, 32, 112, 112) |
| ReLU | Activation | (N, 32, 112, 112) |
| Max Pooling | 2 × 2, stride 2 | (N, 32, 56, 56) |
| Flatten | Vector representation | (N, 100352) |
| Fully Connected | 10 output neurons | (N, 10) |

The flattening dimension is:

\[
32 \times 56 \times 56 = 100352
\]

The final output contains 10 logits for each image.

This is a simplified example intended to demonstrate data flow, not an optimized production architecture.

---

## 6. Feature Extraction vs Classification

These two stages have different objectives.

| Feature Extraction | Classification |
|---|---|
| Learns visual patterns | Predicts target categories |
| Uses convolutional operations | Uses a classification head |
| Produces feature maps | Produces class scores |
| Focuses on image representation | Focuses on decision-making |
| Transforms raw pixels into features | Maps features to predictions |

### Example: Plant Disease Classification

**Feature Extraction:**

The CNN processes leaf images and learns representations related to spots, texture, color, and shape.

**Classification:**

The classification head uses these representations to predict the disease category.

Both stages work together to produce the final prediction.

---

## 7. Global Average Pooling (GAP)

Flattening is not the only way to connect feature extraction to classification.

Another common technique is Global Average Pooling.

### 7.1 What Is Global Average Pooling?

Global Average Pooling calculates the average value of each feature map across its entire spatial area.

Suppose a feature map has dimensions:

\[
7 \times 7
\]

Global Average Pooling calculates one average value from those 49 positions.

If a layer produces 512 feature maps, GAP produces:

\[
512
\]

values per image.

### 7.2 Why Is GAP Useful?

- Reduces spatial dimensions.
- Avoids a large flattened feature vector.
- Can reduce the number of parameters in the classification head.
- Is commonly used in modern CNN architectures.

### 7.3 Flattening vs Global Average Pooling

| Flattening | Global Average Pooling |
|---|---|
| Converts all spatial values into a vector | Averages each feature map |
| Retains individual spatial values | Summarizes each feature map |
| Can produce large vectors | Produces one value per channel |
| May lead to large dense layers | Often enables smaller classification heads |

GAP is not universally better. The choice depends on the architecture and task.

---

## 8. Python Implementation Using PyTorch

The following example demonstrates a simple CNN architecture and the shape transformations at different stages.

```python
import torch
import torch.nn as nn


class CNNArchitecture(nn.Module):

    def __init__(self, num_classes=10):
        super().__init__()

        # Feature extraction
        self.features = nn.Sequential(
            nn.Conv2d(3, 16, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(kernel_size=2),

            nn.Conv2d(16, 32, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(kernel_size=2)
        )

        # Classification
        self.classifier = nn.Sequential(
            nn.Flatten(),
            nn.Linear(32 * 56 * 56, num_classes)
        )

    def forward(self, x):
        x = self.features(x)
        x = self.classifier(x)
        return x


model = CNNArchitecture(num_classes=10)

# Batch of 4 RGB images
input_tensor = torch.randn(4, 3, 224, 224)

output = model(input_tensor)

print("Input shape:", input_tensor.shape)
print("Output shape:", output.shape)
```

Expected output:

```text
Input shape: torch.Size([4, 3, 224, 224])
Output shape: torch.Size([4, 10])
```

### 8.1 Inspecting Intermediate Feature Maps

```python
x = input_tensor

for layer in model.features:
    x = layer(x)
    print(layer.__class__.__name__, x.shape)
```

Expected output shapes:

```text
Conv2d      torch.Size([4, 16, 224, 224])
ReLU        torch.Size([4, 16, 224, 224])
MaxPool2d   torch.Size([4, 16, 112, 112])
Conv2d      torch.Size([4, 32, 112, 112])
ReLU        torch.Size([4, 32, 112, 112])
MaxPool2d   torch.Size([4, 32, 56, 56])
```

This is useful for understanding how image dimensions and feature channels change as data moves through a CNN.

### 8.2 Implementing Global Average Pooling

```python
gap = nn.AdaptiveAvgPool2d((1, 1))

feature_maps = torch.randn(4, 512, 7, 7)

output = gap(feature_maps)

print(output.shape)
```

Output:

```text
torch.Size([4, 512, 1, 1])
```

The tensor can then be flattened into:

```text
torch.Size([4, 512])
```

Each image now has 512 feature values.

---

## 9. Connection to Modern CNN Architectures

Modern CNN architectures may use more sophisticated designs than a simple sequence of convolution, activation, and pooling layers.

Examples include:

### 9.1 LeNet

One of the early CNN architectures, developed for handwritten digit recognition.

### 9.2 AlexNet

A landmark deep CNN architecture that demonstrated the effectiveness of deep learning for large-scale image classification.

### 9.3 VGG

Uses repeated convolutional blocks, commonly with small 3 × 3 convolution filters.

### 9.4 ResNet

Introduces residual connections that help train very deep neural networks.

### 9.5 EfficientNet

Uses a compound scaling strategy to balance network depth, width, and input resolution.

EfficientNet-B0 is relevant to LeafScanAI because it is the architecture used in that project.

**Important:** These architectures do not all follow an identical layer arrangement. Their internal designs differ significantly.

---

## 10. Practical Connection to LeafScanAI

LeafScanAI uses EfficientNet-B0 for plant disease classification.

The architecture can be understood through the same two broad stages:

**Feature Extraction:**

EfficientNet-B0 learns visual representations from input leaf images.

These representations may capture useful patterns associated with leaf texture, color variation, spots, and other disease-related characteristics.

**Classification:**

The classification head maps the extracted features to the target disease categories.

The complete model produces scores for the classes used during training.

Understanding the separation between feature extraction and classification is useful when working with:

- Transfer learning
- Freezing and unfreezing layers
- Replacing classification heads
- Fine-tuning pretrained models
- Inspecting intermediate feature maps

These subjects will be covered in later CNN sections.

---

## 11. Common Misconceptions

**1. Every CNN must contain a fully connected layer.**

No. Some CNN architectures use global average pooling and other classification-head designs without traditional large fully connected layers.

**2. A feature map is the same as the original image.**

No. A feature map is a learned numerical representation produced by a network operation.

**3. Every convolutional filter detects only one fixed feature.**

A filter learns weights during training. Its actual response depends on the learned weights and input data.

**4. Pooling and convolution perform the same operation.**

No. Convolution applies learned filters, whereas pooling performs a reduction operation over local regions.

**5. More layers always produce a better CNN.**

No. Architecture depth must be balanced against data, computational resources, optimization, and generalization.

**6. Softmax must always be applied inside the model.**

No. For classification with PyTorch `CrossEntropyLoss`, the model should generally return raw logits.

---

## 12. Key Takeaways

- A CNN transforms raw image data into learned feature representations.
- CNN architecture can be understood through feature extraction and classification stages.
- Convolutional layers produce feature maps.
- Multiple filters produce multiple output channels.
- Activation functions introduce non-linearity.
- Pooling can reduce spatial dimensions.
- Flattening converts feature maps into vectors.
- Global Average Pooling summarizes each feature map.
- Fully connected layers are commonly used for classification but are not mandatory in every CNN.
- Modern CNN architectures use different design strategies to improve performance and efficiency.

---

## 13. Interview Questions

**Q1. What are the two main stages of a CNN?**

Feature extraction and classification.

**Q2. What is a feature map?**

A feature map is the numerical output produced by a convolutional or feature-processing operation.

**Q3. What determines the number of output channels in a standard convolutional layer?**

The number of output filters.

**Q4. What is the purpose of an activation function?**

It introduces non-linearity so that the network can learn complex relationships.

**Q5. What is the purpose of pooling?**

Pooling reduces spatial dimensions and summarizes information from local regions.

**Q6. What is flattening?**

Flattening converts multidimensional feature representations into a one-dimensional vector per sample while preserving the batch dimension.

**Q7. What is Global Average Pooling?**

It calculates the spatial average of each feature map, producing one value per channel.

**Q8. What is the difference between feature extraction and classification?**

Feature extraction learns useful representations, while classification maps those representations to target categories.

**Q9. Does every CNN use fully connected layers?**

No. Some architectures use global average pooling followed by a smaller classification layer or another prediction head.

**Q10. What is the difference between logits and probabilities?**

Logits are raw model scores. Probabilities are normalized values, commonly obtained through softmax for mutually exclusive multiclass classification.

---

## 14. References and Further Learning

- [CS231n – Convolutional Neural Networks](https://cs231n.stanford.edu/)
- [PyTorch Conv2d Documentation](https://docs.pytorch.org/docs/stable/generated/torch.nn.Conv2d.html)
- [PyTorch MaxPool2d Documentation](https://docs.pytorch.org/docs/stable/generated/torch.nn.MaxPool2d.html)
- [PyTorch AdaptiveAvgPool2d Documentation](https://docs.pytorch.org/docs/stable/generated/torch.nn.AdaptiveAvgPool2d.html)
- [PyTorch CrossEntropyLoss Documentation](https://docs.pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html)
- [EfficientNet Paper](https://arxiv.org/abs/1905.11946)
- [ResNet Paper](https://arxiv.org/abs/1512.03385)

---

**Next Topic:** `06_CNN_Advantages_Limitations.md`

We will evaluate CNNs from an engineering perspective: their advantages, limitations, computational trade-offs, data requirements, and when CNNs are appropriate.