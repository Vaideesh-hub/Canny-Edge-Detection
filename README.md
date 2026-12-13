# Canny-Edge-Detection

## AIM
To detect the edges in an image using the Canny Edge Detection technique with OpenCV in Python.

## ALGORITHM
1. Import the required libraries such as OpenCV and Matplotlib.
2. Read the input image using cv2.imread().
3. Convert the input image into grayscale using cv2.cvtColor().
4. Apply Gaussian Blur to remove noise from the image.
5. Apply the Canny Edge Detection algorithm using cv2.Canny().
6. Display the original image and the detected edge image using Matplotlib.
7. Save the final edge-detected image.

## Program
```
import cv2
import matplotlib.pyplot as plt
image = cv2.imread("pepper.jpeg")
plt.imshow(image[:,:,::-1])
plt.title("Original Image")
```

## Output

<img width="731" height="430" alt="Screenshot 2026-12-13 115422" src="https://github.com/user-attachments/assets/f85279f1-6620-4a23-a303-8be26564c866" />

## Program
```
# Apply Gaussian Blur to reduce noise
blurred = cv2.GaussianBlur(image, (5, 5), 1.4)
plt.imshow(blurred[:,:,::-1])
plt.title("Gaussian Blurred")
```

## Output

<img width="802" height="427" alt="Screenshot 2026-12-13 115427" src="https://github.com/user-attachments/assets/1db0733d-32f3-4014-8798-4875e798769f" />

## Program
```
# Apply Canny Edge Detection
#Canny edge detection
edges = cv2.Canny(blurred, threshold1 = 180, threshold2 = 200)
plt.imshow(edges, cmap="gray")
plt.title("Canny Edge Detection")
```

## Output

<img width="863" height="437" alt="Screenshot 2026-12-13 115432" src="https://github.com/user-attachments/assets/bd70263e-e468-48ce-9652-85128eb2eedd" />

## Program
```
#Comparision of Images.
plt.figure(figsize=(12, 4))

plt.subplot(1, 3, 1)
plt.imshow(image[:,:,::-1])
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 3, 2)
plt.imshow(blurred[:,:,::-1])
plt.title("Gaussian Blurred")
plt.axis("off")

plt.subplot(1, 3, 3)
plt.imshow(edges, cmap="gray")
plt.title("Canny Edge Detection")
plt.axis("off")

plt.tight_layout()
plt.show()
```

## Output

<img width="1215" height="258" alt="Screenshot 2026-12-13 115440" src="https://github.com/user-attachments/assets/81526849-dbce-4a14-a80e-df79e96e4b4c" />


