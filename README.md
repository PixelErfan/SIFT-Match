# SIFT-Based Template Matching with Confidence

This project demonstrates robust object detection using **SIFT (Scale-Invariant Feature Transform)** features, **FLANN-based matching**, and **RANSAC homography estimation**.  
Unlike classical template matching, this method is resistant to **scale, rotation, and perspective changes**.

---

## 🔬 Methodology (Step by Step)

### 1. Feature Extraction
- Keypoints and descriptors are extracted from both the **scene image** and the **template image** using **SIFT**.  
- These keypoints are scale- and rotation-invariant, making them ideal for robust object detection.

### 2. Feature Matching
- The descriptors are matched using **FLANN (Fast Library for Approximate Nearest Neighbors)**.  
- **Lowe’s Ratio Test** is applied to filter out ambiguous matches and keep only the strongest correspondences.

### 3. Homography Estimation
- The remaining good matches are used to compute a **homography matrix** with **RANSAC**.  
- RANSAC helps eliminate outliers and ensures that only geometrically consistent matches are considered.

### 4. Confidence Calculation
- We calculate confidence as:  
  **Confidence = (Number of Inliers) / (Number of Good Matches) × 100%**  
- If the confidence is below a threshold (e.g., 50%), the detection is discarded.

### 5. Visualization
- A **bounding box** is drawn around the detected object in the scene.  
- The **confidence score** is displayed next to the box.  
- Additionally, feature correspondences between the template and scene are visualized.

---

## 📸 Example Outputs

### Scene
![Scene](scene.png)

### Template
![Template](template.png)

### SIFT Detection with Confidence
![SIFT Detection with Confidence](detection.png)

### Feature Correspondences (SIFT) - Confidence
![Feature Correspondences (SIFT)](matches.png)

---

## 📂 How to Run

```bash
pip install opencv-python matplotlib numpy
```

Place your input images in the project folder:
```
scene.png
box.png
```

Run the  notebook:

```bash
Template Matching.ipynb
```

---

## ✅ Advantages of This Method
- Robust to **scale** changes  
- Robust to **rotation**  
- Can handle **perspective distortion**  
- Produces a **confidence score** for reliability

## ⚠️ Limitations
- Requires textured templates (works poorly on flat, uniform objects)  
- Slower than naive template matching due to feature extraction and matching  
- Performance depends on the number of keypoints and image quality  
