# Computer Vision Assignments - ES666

This repository contains four computer vision assignments for the ES666 course. Each assignment covers key concepts in computer vision, from basic to advanced topics.

## Assignment Overview


### Assignment 1: The Chamber of Singular Truths
This assignment explores Singular Value Decomposition (SVD) for image analysis. You will reconstruct images using low-rank approximations and separate background from moving objects in video frames using SVD.

**Key Topics:** SVD, Image Reconstruction, Background-Foreground Separation

**Results:**
- Image Reconstruction with different numbers of singular values:
  ![Reconstructed images with k=10, 50, 100](images/1.1.png)
- Reconstruction Error Plot:
  ![Mean Squared Error vs. Number of Singular Values](images/1.2.png)
- Background-Foreground Separation:
  ![Original frame, extracted background, and extracted foreground](images/1.3.png)


### Assignment 2: Mosaic of Whispers
This assignment focuses on image denoising and feature detection. You will apply different filters to remove noise, detect corners using the Harris method, and match features between images.

**Key Topics:** Image Denoising, Harris Corner Detection, Feature Matching

**Results:**
- Denoising Comparison:
  ![Noisy Input, Bilateral Filter, and Median Filter results](images/2.1.png)
- Harris Corner Detection:
  ![Detected corners on Key and Mosaic images](images/2.2.png)
- Feature Matching:
  ![Template matching within the mosaic](images/2.3.png)


### Assignment 3: The Hall of Convergence
This assignment covers image stitching and panorama creation. You will estimate homographies between images, use RANSAC to find robust matches, and stitch images together to form a mosaic.

**Key Topics:** Image Stitching, Homography Estimation, RANSAC

**Results:**
- Warped Regions:
  ![Warped image fragment aligned to the reference plane](images/3.1.png)
- RANSAC Matches:
  ![Correct feature matches identified by RANSAC](images/3.2.png)
- Final Stitched Mosaic:
  ![Final stitched image](images/3.3.png)


### Assignment 4: The Flux of Motion
This assignment investigates motion in videos. You will estimate optical flow using the Lucas-Kanade method, perform motion compensation, and extract hidden messages using steganography.

**Key Topics:** Optical Flow, Lucas-Kanade, Motion Compensation, Steganography

**Results:**
- Optical Flow Field:
  ![Video frame with arrows showing motion direction](images/4.1.png)
- Motion Compensation:
  ![Predicted (warped) frame and actual frame comparison](images/4.2.png)
- Decoded Message:
  ![Image revealing the hidden text](images/4.3.png)

## Technologies Used
- Python
- NumPy
- OpenCV
- Matplotlib
- SciPy

## How to Run
Each assignment is in a Jupyter Notebook (`.ipynb`). You can run them using:
1. Jupyter Notebook / JupyterLab
2. Visual Studio Code with the Jupyter extension
3. Google Colab

Install dependencies:
```
pip install numpy opencv-python matplotlib scipy imageio moviepy scikit-image
```
