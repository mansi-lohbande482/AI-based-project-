AI-Skin-Disease-Detection/
│
├── data/
│   ├── raw/
│   ├── processed/
│
├── notebooks/
│   ├── data_visualization.ipynb
│
├── src/
│   ├── data_collection.py
│   ├── data_preprocessing.py
│
├── requirements.txt
├── README.md
└── main.py
import os
import requests
from tqdm import tqdm

# Create directories
def create_directories():
    os.makedirs("data/raw", exist_ok=True)
    print("Directories created successfully!")

# Download sample dataset images (Example URLs)
def download_images(image_urls):
    for idx, url in enumerate(tqdm(image_urls)):
        try:
            response = requests.get(url)
            with open(f"data/raw/image_{idx}.jpg", "wb") as f:
                f.write(response.content)
        except Exception as e:
            print(f"Error downloading {url}: {e}")

if __name__ == "__main__":
    create_directories()  
    import os
import cv2
import numpy as np

RAW_PATH = "data/raw"
PROCESSED_PATH = "data/processed"
IMG_SIZE = 224

def create_processed_folder():
    os.makedirs(PROCESSED_PATH, exist_ok=True)

def preprocess_image(image_path):
    image = cv2.imread(image_path)
    image = cv2.resize(image, (IMG_SIZE, IMG_SIZE))
    image = image / 255.0  # Normalize
    return image

def preprocess_dataset():
    create_processed_folder()

    for file in os.listdir(RAW_PATH):
        img_path = os.path.join(RAW_PATH, file)
        processed_img = preprocess_image(img_path)

        save_path = os.path.join(PROCESSED_PATH, file)
        cv2.imwrite(save_path, processed_img * 255)

    print("Preprocessing completed successfully!")

if __name__ == "__main__":
    preprocess_dataset()
import os
import matplotlib.pyplot as plt
import cv2

path = "data/raw"
images = os.listdir(path)

for img_name in images[:5]:
    img = cv2.imread(os.path.join(path, img_name))
    plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
    plt.title(img_name)
    plt.show()
numpy
opencv-python
matplotlib
requests
tqdm
from src.data_collection import create_directories
from src.data_preprocessing import preprocess_dataset

if __name__ == "__main__":
    print("Starting Week 1 & Week 2 Tasks...")
    create_directories()
    preprocess_dataset()
    print("Completed Successfully!")


    # Example image URLs (Replace with real dataset URLs)
    sample_urls = [
        "https://example.com/image1.jpg",
        "https://example.com/image2.jpg"
    ]

    download_images(sample_urls)
