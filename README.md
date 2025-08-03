# Task 1: Preparing the Person's Image

## Step 1: Capture a High-Quality Image

![Captured Person - original_fg.jpg](./Foreground.jpg)

- Downloaded a girl's image from google 
  - **Size**: 2604 x 4624 pixels  
  - **Type**: JPEG image  
  - **File Size**: 1.9 MB  
  - **Folder**: Flam Assignment 

![Captured Background - Background.jpg](./Background.jpg)

- Used a plain environment of Eiffel Tower scene by downloading via google  
  - **Size**: 1836 x 3264 pixels  
  - **Type**: JPEG image  
  - **File Size**: 794.8 kB  
  - **Folder**: Flam Assignment   

---

## Step 2: Remove the Background

- Removed the background using OpenCV only
- Used the **Magnetic Lasso Tool** to precisely select the person's boundary
- Inverted the selection and deleted the background
![Background removed Image](./girl_no_bg.png)

---

## Step 3: Blend the Image

- Copied the person’s image onto the background
- Scaled and positioned it to match the scene's perspective

## Final Blended Image:

![Final Blended Image](./Merged_Image.png)

---


