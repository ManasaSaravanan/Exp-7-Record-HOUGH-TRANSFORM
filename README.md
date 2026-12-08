# Lane Detection
# MANASA S
# 212224220059
# Aim

To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.

# Learning Objective
Understand each stage of image processing
Learn how to build a complete computer vision pipeline
Practice writing code in guided sections

# Software Used

Anaconda – Python 3.7
Jupyter Notebook / VS Code
OpenCV (cv2)
NumPy
Matplotlib

# Algorithm & Explanation
Step 1: Import Libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt
Step 2: Read the Image
# Read the image using OpenCV

```
import cv2
import numpy as np
import matplotlib.pyplot as plt
image = cv2.imread("road.png")
if image is None:
    raise FileNotFoundError("Image not found. Check the file path.")

image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)###
```
Step 3: Convert to Grayscale

# Convert to grayscale.

```
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)###
```
Step 4: Display Images
```
plt.figure(figsize=(10,5))

plt.subplot(1,2,1)
plt.imshow(image_rgb)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(gray, cmap="gray")
plt.title("Grayscale Image")
plt.axis("off")

plt.tight_layout()
plt.show()
```

Step 5: Thresholding
# Apply thresholding
```
threshold = 150
_, thresh = cv2.threshold(
    gray, threshold, 255, cv2.THRESH_BINARY
)

plt.figure(figsize=(6,5))
plt.imshow(thresh, cmap="gray")
plt.title("Thresholded Image")
plt.axis("off")
plt.show()
```

Step 6: Region of Interest (ROI)

# Perform Edge Detection
```
# ROI masking already provided
height, width = threshold.shape

# Define a broad polygonal region of interest
roi_vertices = np.array([[
    (0, height),
    (0, int(height * 0.45)),
    (width, int(height * 0.45)),
    (width, height)
]], dtype=np.int32)

roi_mask = np.zeros_like(threshold)
cv2.fillPoly(roi_mask, roi_vertices, 255)
roi_image = cv2.bitwise_and(threshold, roi_mask)
```

Step 7: Edge Detection (Canny)
```
edges = cv2.Canny(roi_masked, 50, 150)

plt.figure(figsize=(6,5))
plt.imshow(edges, cmap="gray")
plt.title("Edge Detected Image")
plt.axis("off")
plt.show()
```

Step 8: Gaussian Blur

# Apply Gaussian Blur
```
smoothed = cv2.GaussianBlur(edges, (5,5), 0)

plt.figure(figsize=(6,5))
plt.imshow(smoothed, cmap="gray")
plt.title("Gaussian Blurred Image")
plt.axis("off")
plt.show()
```

Step 9: Hough Transform
# Detect lines using Hough Transform

```lines = cv2.HoughLinesP(
    smoothed,
    rho=1,
    theta=np.pi/180,
    threshold=30,
    minLineLength=30,
    maxLineGap=150
)

line_image = np.zeros_like(image)

if lines is not None:
    for line in lines:
        x1, y1, x2, y2 = np.array(line).flatten()

        cv2.line(
            line_image,
            (x1, y1),
            (x2, y2),
            (0, 255, 0),
            5
        )

plt.figure(figsize=(8,5))
plt.imshow(cv2.cvtColor(line_image, cv2.COLOR_BGR2RGB))
plt.title("Detected Lines")
plt.axis("off")
plt.show()
```
# Final Lane Detection Output
```
final_output = cv2.addWeighted(
    image, 0.8, line_image, 1.0, 0
)

plt.figure(figsize=(10,5))
plt.imshow(cv2.cvtColor(final_output, cv2.COLOR_BGR2RGB))
plt.title("Final Lane Detection Output")
plt.axis("off")
plt.show()
```
Step 10: Lane Detection Logic

# Expected Output

Original image

<img width="367" height="467" alt="image" src="https://github.com/user-attachments/assets/3f49c97f-9e74-4ec7-bff2-abd4c8c0d75e" />

Grayscale image

<img width="331" height="457" alt="image" src="https://github.com/user-attachments/assets/d69adf78-51e8-43da-8282-3ec27d201b2d" />

Gaussian Blur image

<img width="285" height="400" alt="image" src="https://github.com/user-attachments/assets/16df78a1-dc75-4830-a59f-f1cebeb61da0" />

ROI masked image

<img width="290" height="400" alt="image" src="https://github.com/user-attachments/assets/d4435d3e-8d49-4947-bdbe-f914d6e52c33" />


Edge detected image

<img width="286" height="400" alt="image" src="https://github.com/user-attachments/assets/2e3d589d-0e00-4c32-96ab-c64de91cfa9b" />

Detected lines

<img width="285" height="392" alt="image" src="https://github.com/user-attachments/assets/270c0ed0-a85e-4b63-a675-3ffe5d0130b7" />


Final lane detection output

<img width="337" height="465" alt="image" src="https://github.com/user-attachments/assets/46e8f243-bfa1-4132-96f4-8f5435fcbf1b" />

# Result
Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.
