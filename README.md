# Sketch2Fashion

---

## Overview
**Sketch2Fashion** is a generative AI project that transforms simple clothing sketches into photorealistic fashion images. The goal is to help designers, retailers, and consumers visualize fashion concepts quickly, supporting applications like:  

- Design prototyping  
- Virtual try-ons  
- E-commerce product visualization  
- Custom clothing generation  

Using GAN-based models (Pix2Pix and SPADE), Sketch2Fashion preserves garment structure and details while generating high-quality images from sparse sketch inputs.

---

## Key Features
- Converts hand-drawn fashion sketches into realistic RGB images  
- Maintains garment structure using spatially-adaptive normalization (SPADE)  
- Supports virtual try-on and rapid fashion prototyping workflows  
- Data augmentation and preprocessing to improve generalization  

---

## Tech Stack
- **Frameworks**: TensorFlow, Keras  
- **Models**: Pix2Pix, SPADE (planned)  
- **Data**: DeepFashion paired sketch-image dataset (~79k pairs)  
- **Tools**: HDF5 for image storage, TensorBoard for monitoring, Python for preprocessing and training  

---

## How it Works
1. **Preprocessing**: Sketches converted to RGB, resized to 256×256, and normalized; target images also normalized.  
2. **Data Augmentation**: Random flips, crops, and jitter applied for better generalization.  
3. **Generator**: U-Net with skip connections transforms sketches into photorealistic images.  
4. **Discriminator**: PatchGAN evaluates real vs generated images.  
5. **Training**: Combines GAN loss + L1 reconstruction loss, optimized with Adam.  
6. **Evaluation**: Performance tracked via FID, LPIPS, and visual inspection.

---

## Results
- Generated images retain the outline and structure of input sketches  
- Early experiments demonstrated the potential of GANs for sketch-to-image translation  
- Identified challenges like mode collapse and training instability, informing future improvements  

**Next Steps**: Incorporate SPADE, spectral normalization, and advanced stabilization techniques to improve realism and output consistency.
