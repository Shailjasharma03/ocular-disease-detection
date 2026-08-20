# Ocular Disease Detection Using Deep Learning

A web-based application that detects ocular diseases — including cataract, 
glaucoma, diabetic retinopathy, macular degeneration, and hypertension-related 
retinal changes — from fundus (retina) images using convolutional neural 
networks (CNN).

## Overview
Built as a final-year team project (3 members), this system uses transfer 
learning with VGG and ResNet architectures as feature extractors to classify 
retinal fundus images. The model achieved 93% accuracy on cataract detection, 
one of the strongest-performing categories. Results are displayed as a 
disease-probability graph for each uploaded image.

## Tech Stack
- **Backend:** Python, TensorFlow, Keras, OpenCV
- **Frontend:** HTML, CSS
- **Model:** CNN with VGG/ResNet transfer learning
- **Dataset:** [Retinal Disease Classification (Kaggle)](https://www.kaggle.com/datasets/andrewmvd/retinal-disease-classification/data)

## How to Run
1. Clone this repository:
   \`\`\`
   git clone https://github.com/Shailjasharma03/ocular-disease-detection.git
   \`\`\`
2. Install dependencies:
   \`\`\`
   pip install tensorflow keras opencv-python numpy pandas matplotlib flask
   \`\`\`
   *(edit this list if your actual backend uses different packages — check your requirements.txt if you have one)*
3. Run the application:
   \`\`\`
   python app.py
   \`\`\`
   *(replace with your actual entry-point filename)*
4. Open your browser to `http://localhost:5000` (or whichever port your app uses)

## Results
- Cataract detection: 93% accuracy
- [Add other per-disease accuracy numbers if you have them]

## Team
Built collaboratively by Shailja Sharma, Ishita Koladiya, and Sarthak Darooka, 
under the guidance of Prof. Pallav, Silver Oak University.
