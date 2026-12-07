# EX : 09 Implementation of Erosion and Dilation
# Developed By: HARISH KUMAR S
# Register Number: 212224230091

### AIM : 
To implement morphological image processing operations such as Erosion and Dilation using Python and OpenCV.

### PROCEDURE :
1. Open Jupyter Notebook and import the required libraries: OpenCV, NumPy, and Matplotlib.
2. Create a blank image using NumPy.
3. Add text to the image using the cv2.putText() function.
4. Display the input image using Matplotlib.
5. Create a 3×3 square kernel using NumPy.
6. Apply Erosion using the cv2.erode() function to shrink the text.
7. Display the eroded image.
8. Apply Dilation using the cv2.dilate() function to expand the text.
9. Display the dilated image and compare the results.

### PROGRAM :
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'HARISH KUMAR S', (150, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('on')
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)
# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('on')
# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)
# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('on')
```



## Output:

### Display the input Image

<img width="403" height="381" alt="Screenshot 2026-12-07 234046" src="https://github.com/user-attachments/assets/f60439d4-d67a-4948-9934-4a545f6c1949" />



### Display the Eroded Image

<img width="395" height="401" alt="Screenshot 2026-12-07 234053" src="https://github.com/user-attachments/assets/f7635757-8153-42f5-b7d4-ef18886577eb" />


### Display the Dilated Image

<img width="365" height="385" alt="Screenshot 2026-12-07 234103" src="https://github.com/user-attachments/assets/1783f7c0-e6f3-4d83-9077-8b312f129cba" />


## Result
Thus the generated text image is eroded and dilated using python and OpenCV.
