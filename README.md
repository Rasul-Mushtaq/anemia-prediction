## Anemia Detection from Conjunctival Images

This project implements a deep learning pipeline to identify signs of anemia by analyzing photos of the inner eyelid (conjunctiva). The goal is to provide a non invasive screening tool using computer vision.

### Project Overview
* **Model Architecture:** EfficientNetB0 (Fine-tuned)
* **Interface:** Gradio web app for real-time inference

### Technical Workflow
1. **Data Prep:** Raw images are extracted from archives and organized into class-based directories.
2. **Training Strategy:** We used a two-phase approach. First, we trained the classification head, then we performed selective fine-tuning on the last 20 layers of the EfficientNet base while keeping BatchNormalization layers frozen to maintain stability.
3. **Optimization:** Balanced class weights were calculated to handle the dataset distribution, and the model was optimized using binary crossentropy.
4. **Deployment:** A Gradio interface handles image resizing and normalization to match the training pipeline exactly.

### Current Performance
The model achieves approximately 78% validation accuracy with high recall for anemic cases. The prediction pipeline is verified to maintain parity between the training environment and the user interface.

### Project Overview
For this project I have used this public data set from Mendeley Data: [CP-AnemiC (A Conjunctival Pallor) Dataset from Ghana](https://data.mendeley.com/datasets/m53vz6b7fx/1)
