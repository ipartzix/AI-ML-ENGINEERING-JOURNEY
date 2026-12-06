# Image Representation in Deep Learning

## 1. Introduction

A digital image is a numerical representation of visual information.

Humans see an image as objects, colors, shapes, and patterns. However, computers do not directly understand visual information. They process images as numerical data.

In deep learning, an image is represented as an array of numerical values. These values describe the intensity or color information of individual pixels.

CNNs process these numerical representations to learn meaningful visual features.

### Learning Objectives

After studying this topic, you should understand:

- What a digital image is
- What pixels and pixel values represent
- How grayscale and RGB images differ
- Image height, width, and channels
- How images are represented as arrays and tensors
- The difference between image dimensions and tensor dimensions
- How image representation works in PyTorch

---

## 2. What Is a Digital Image?

A digital image is a collection of small elements called **pixels (picture elements)**.

Each pixel stores numerical information representing the image at a particular spatial location.

An image is formed by arranging these pixels in rows and columns.

For example, consider a simple grayscale image:

\[
I =
\begin{bmatrix}
0 & 50 & 100 \\
150 & 200 & 255 \\
100 & 150 & 200
\end{bmatrix}
\]

This is a grayscale image containing:

- 3 rows
- 3 columns
- 9 pixels

Each number represents the intensity of a pixel.

The complete matrix represents the image.

### Key Concept

A computer represents an image as numerical data rather than understanding it visually as a human does.

---

## 3. Pixels and Pixel Values

### 3.1 What Is a Pixel?

A pixel is the smallest addressable element of a digital image.

Every pixel has a numerical value or a collection of numerical values depending on the image representation.

For a grayscale image, each pixel typically stores one intensity value.

For an RGB image, each pixel stores three color-channel values.

### 3.2 Pixel Intensity

For a standard 8-bit grayscale image, pixel values range from:

\[
0 \leq P \leq 255
\]

Where:

- 0 represents black.
- 255 represents white.
- Values between 0 and 255 represent different shades of gray.

Example:

| Pixel value | Appearance |
|---:|---|
| 0 | Black |
| 50 | Dark gray |
| 100 | Medium-dark gray |
| 150 | Medium-light gray |
| 200 | Light gray |
| 255 | White |

### 3.3 Why Do Pixel Values Range from 0 to 255?

An 8-bit unsigned integer can represent:

\[
2^8 = 256
\]

Different integer values:

\[
0,1,2,\ldots,255
\]

Therefore, an 8-bit grayscale image can represent 256 intensity levels.

**Important:** Not every image uses 8-bit values. Images can also use higher bit depths, floating-point values, or other encodings.

---

## 4. Types of Image Representation

Images can be represented in different ways depending on the information they contain.

### 4.1 Binary Image

A binary image contains only two possible pixel values.

Commonly:

\[
P \in \{0,1\}
\]

Where:

- 0 represents black.
- 1 represents white.

Applications:

- Document processing
- Image segmentation masks
- Object boundary extraction

### 4.2 Grayscale Image

A grayscale image contains intensity information without color information.

For an 8-bit grayscale image:

\[
P \in [0,255]
\]

Each pixel requires one intensity value.

Example:

<escape>
[
[0, 50, 100],
[150, 200, 255],
[100, 150, 200]
]
</escape>

Applications:

- Medical image processing
- Document analysis
- Edge detection
- Industrial inspection

### 4.3 RGB Image

RGB stands for:

- R: Red
- G: Green
- B: Blue

An RGB image stores three values for each pixel.

For an 8-bit RGB image:

\[
R,G,B \in [0,255]
\]

Example:

| R | G | B | Color |
|---:|---:|---:|---|
| 255 | 0 | 0 | Red |
| 0 | 255 | 0 | Green |
| 0 | 0 | 255 | Blue |
| 255 | 255 | 255 | White |
| 0 | 0 | 0 | Black |
| 255 | 255 | 0 | Yellow |

An RGB image is represented using three channels.

For an image of height 224 and width 224:

\[
224 \times 224 \times 3
\]

The final dimension represents the three color channels.

### 4.4 RGBA Image

RGBA stands for:

- R: Red
- G: Green
- B: Blue
- A: Alpha

The alpha channel represents transparency information.

An RGBA image contains four values per pixel.

Example:

\[
H \times W \times 4
\]

RGBA is commonly used in graphics and image composition.

---

## 5. Image Dimensions: Height, Width, and Channels

An image has three important dimensions:

### 5.1 Height (H)

Height represents the number of pixel rows in an image.

### 5.2 Width (W)

Width represents the number of pixel columns in an image.

### 5.3 Channels (C)

Channels represent the number of separate information planes in an image.

Examples:

| Image type | Height | Width | Channels |
|---|---:|---:|---:|
| Grayscale | 224 | 224 | 1 |
| RGB | 224 | 224 | 3 |
| RGBA | 224 | 224 | 4 |

For an RGB image:

\[
H \times W \times C
\]

\[
224 \times 224 \times 3
\]

Total number of scalar pixel values:

\[
224 \times 224 \times 3 = 150,528
\]

For a grayscale image of the same resolution:

\[
224 \times 224 \times 1 = 50,176
\]

Therefore, an RGB image contains three times as many channel values as a grayscale image of the same dimensions.

---

## 6. How Is an Image Stored as an Array?

A computer can represent an image using multidimensional arrays.

### 6.1 Grayscale Image

A grayscale image uses a two-dimensional array:

\[
I \in \mathbb{R}^{H \times W}
\]

Example:

```python
import numpy as np

grayscale_image = np.array([
    [0, 50, 100],
    [150, 200, 255],
    [100, 150, 200]
])

print(grayscale_image.shape)
# (3, 3)
```

The shape indicates:

- 3 rows
- 3 columns

### 6.2 RGB Image

An RGB image uses a three-dimensional array in the common HWC representation.

\[
I \in \mathbb{R}^{H \times W \times C}
\]

Example:

```python
import numpy as np

rgb_image = np.zeros((224, 224, 3), dtype=np.uint8)

print(rgb_image.shape)
# (224, 224, 3)
```

This creates an empty black RGB image.

The dimensions indicate:

- Height = 224
- Width = 224
- Channels = 3

**Note:** This is a NumPy representation. Deep learning frameworks may use different dimension orders.

---

## 7. Image Representation as a Tensor

A tensor is a generalized multidimensional array.

It is the fundamental data structure used by deep learning frameworks such as PyTorch and TensorFlow.

Depending on the number of dimensions, data can be represented as:

| Tensor dimension | Common name | Example |
|---|---|---|
| 0D | Scalar | 5 |
| 1D | Vector | [1, 2, 3] |
| 2D | Matrix | [[1, 2], [3, 4]] |
| 3D | 3D tensor | Image with channels |
| 4D | 4D tensor | Batch of images |

An individual RGB image can be represented as a three-dimensional tensor.

A batch of RGB images can be represented as a four-dimensional tensor.

### 7.1 Why Does CNN Use Tensors?

CNN operations work on numerical data.

Image tensors provide the structured numerical representation required for operations such as:

- Convolution
- Activation
- Pooling
- Matrix multiplication
- Gradient computation

During training, these operations transform image tensors into learned feature representations.

---

## 8. Image Tensor Dimensions: HWC vs CHW

One important concept in deep learning is the order of image dimensions.

Two common formats are:

### 8.1 HWC Format

HWC stands for:

- H = Height
- W = Width
- C = Channels

Example:

\[
224 \times 224 \times 3
\]

This format is commonly used by NumPy and many image-processing libraries.

### 8.2 CHW Format

CHW stands for:

- C = Channels
- H = Height
- W = Width

Example:

\[
3 \times 224 \times 224
\]

PyTorch generally expects individual image tensors in CHW format.

### 8.3 NHWC vs NCHW

When multiple images are grouped into a batch, an additional dimension is introduced.

**NHWC:**

\[
N \times H \times W \times C
\]

**NCHW:**

\[
N \times C \times H \times W
\]

Where:

- N = Batch size
- C = Number of channels
- H = Height
- W = Width

Example: A batch of 32 RGB images of size 224 × 224:

| Format | Tensor shape |
|---|---|
| NHWC | (32, 224, 224, 3) |
| NCHW | (32, 3, 224, 224) |

**Important:** PyTorch's standard `Conv2d` input format is NCHW. TensorFlow commonly uses NHWC by default, although it also supports other formats.

---

## 9. Normalization of Pixel Values

Raw pixel values in an 8-bit image usually range from 0 to 255.

However, neural networks commonly use scaled or normalized input values.

### 9.1 Scaling Pixel Values

A simple normalization method is:

\[
P_{\text{normalized}} = \frac{P}{255}
\]

This transforms the range:

\[
[0,255] \rightarrow [0,1]
\]

Example:

| Original value | Normalized value |
|---:|---:|
| 0 | 0.0 |
| 64 | 0.251 |
| 128 | 0.502 |
| 192 | 0.753 |
| 255 | 1.0 |

### 9.2 Standardization

Another common approach is standardization:

\[
X_{\text{standardized}} = \frac{X-\mu}{\sigma}
\]

Where:

- \(X\) = Original pixel value after any required scaling
- \(\mu\) = Mean
- \(\sigma\) = Standard deviation

Standardization produces values centered around zero with a standard deviation of approximately one, assuming the statistics are calculated over the same data distribution.

### 9.3 Why Is Normalization Important?

Normalization can:

- Improve numerical conditioning.
- Help optimization during training.
- Make input scales more consistent.
- Support compatibility with pretrained models when their expected preprocessing is followed.

**Important:** The normalization strategy must match the model and training setup. Pretrained models often expect specific channel means and standard deviations.

---

## 10. Python Implementation Using NumPy and PyTorch

### 10.1 Create an Image Array Using NumPy

```python
import numpy as np

# Create a 224 x 224 RGB image
image = np.zeros((224, 224, 3), dtype=np.uint8)

print("Image shape:", image.shape)
print("Data type:", image.dtype)
```

Expected output:

```text
Image shape: (224, 224, 3)
Data type: uint8
```

### 10.2 Convert NumPy Image to PyTorch Tensor

```python
import torch
import numpy as np

image = np.zeros((224, 224, 3), dtype=np.uint8)

# Convert NumPy array to PyTorch tensor
image_tensor = torch.from_numpy(image)

print(image_tensor.shape)
```

Output:

```text
torch.Size([224, 224, 3])
```

The tensor is still in HWC format.

### 10.3 Convert HWC to CHW

```python
image_tensor = image_tensor.permute(2, 0, 1)

print(image_tensor.shape)
```

Output:

```text
torch.Size([3, 224, 224])
```

The tensor is now in CHW format.

### 10.4 Convert to Floating Point and Normalize

```python
image_tensor = image_tensor.float() / 255.0

print(image_tensor.dtype)
print(image_tensor.min())
print(image_tensor.max())
```

Expected output:

```text
torch.float32
tensor(0.)
tensor(0.)
```

The image is black, so all pixel values are zero.

### 10.5 Add a Batch Dimension

```python
batch = image_tensor.unsqueeze(0)

print(batch.shape)
```

Output:

```text
torch.Size([1, 3, 224, 224])
```

Now the image has the standard four-dimensional input shape expected by PyTorch CNN layers.

---

## 11. Common Mistakes

### Mistake 1: Confusing Height and Width

An image with shape `(224, 224, 3)` has:

- Height = 224
- Width = 224
- Channels = 3

The first two dimensions are not channels.

### Mistake 2: Confusing HWC and CHW

A NumPy image and a PyTorch CNN input may have different dimension orders.

Always inspect tensor shapes before passing data to a model.

### Mistake 3: Forgetting the Batch Dimension

A single image in CHW format has shape:

```text
(3, 224, 224)
```

A batch of images in NCHW format has shape:

```text
(N, 3, 224, 224)
```

### Mistake 4: Incorrect Normalization

Do not assume every model requires only division by 255.

Follow the preprocessing requirements of the architecture and pretrained weights.

### Mistake 5: Ignoring Data Types

Image arrays may use `uint8`, while model inputs commonly use floating-point tensors.

Convert the data type appropriately before model computation.

---

## 12. Connection to LeafScanAI

In an image classification project such as LeafScanAI, the input image must be converted into the representation expected by the model.

A typical preprocessing pipeline includes:

1. Load the leaf image.
2. Convert it into RGB format if required.
3. Resize it to the model's expected input resolution.
4. Convert the image into a tensor.
5. Scale and normalize pixel values according to the model's preprocessing requirements.
6. Add a batch dimension.
7. Pass the tensor to the trained CNN.

For an EfficientNet-B0 model, the input is commonly represented as:

\[
N \times 3 \times 224 \times 224
\]

The exact preprocessing should match the configuration used during training.

Understanding image representation helps identify shape mismatches, channel-order errors, and incorrect input normalization.

---

## 13. Key Takeaways

- A digital image is represented as numerical data.
- A pixel is the smallest addressable element of a digital image.
- Grayscale images commonly contain one intensity channel.
- RGB images contain three color channels.
- RGBA images contain four channels, including alpha.
- Image dimensions are commonly described using height, width, and channels.
- NumPy commonly represents color images in HWC format.
- PyTorch CNN inputs commonly use NCHW format.
- A batch of images requires an additional batch dimension.
- Normalization helps prepare image data for neural network training.
- Tensors are the fundamental data structures used by deep learning frameworks.

---

## 14. Interview Questions

**Q1. What is a pixel?**

A pixel is the smallest addressable element of a digital image. It stores numerical information about intensity or color.

**Q2. What is the difference between grayscale and RGB images?**

A grayscale image typically contains one intensity channel, while an RGB image contains three color channels.

**Q3. What does image shape (224, 224, 3) represent?**

It represents an image with height 224, width 224, and three color channels.

**Q4. What is a tensor?**

A tensor is a multidimensional array used to represent and process numerical data in deep learning.

**Q5. What is the difference between HWC and CHW?**

HWC represents height, width, and channels. CHW represents channels, height, and width.

**Q6. What is the standard input format for PyTorch Conv2d?**

The standard input format is NCHW: batch size, channels, height, and width.

**Q7. Why do we normalize image data?**

Normalization helps maintain consistent numerical scales and can improve optimization during model training.

**Q8. Why is a batch dimension necessary?**

It allows a model to process multiple samples together in a single forward pass.

**Q9. What is the difference between scaling and standardization?**

Scaling transforms values into a chosen range, such as [0, 1]. Standardization transforms values using a mean and standard deviation.

**Q10. Why must image dimensions be checked before passing data to a CNN?**

Incorrect dimensions or channel ordering can cause shape mismatches and incorrect model inputs.

---

## 15. References and Further Learning

- [NumPy Documentation](https://numpy.org/doc/stable/)
- [PyTorch Tensor Documentation](https://docs.pytorch.org/docs/stable/tensors.html)
- [PyTorch Conv2d Documentation](https://docs.pytorch.org/docs/stable/generated/torch.nn.Conv2d.html)
- [PyTorch Transforms Documentation](https://docs.pytorch.org/vision/stable/transforms.html)
- [CS231n – Image Classification](https://cs231n.stanford.edu/)

---

**Next Topic:** `03_ANN_vs_CNN.md`

Study how traditional Artificial Neural Networks process image data, why fully connected networks become inefficient for images, and how CNNs address these limitations.