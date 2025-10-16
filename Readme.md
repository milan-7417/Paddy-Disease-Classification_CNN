🌾 Paddy Disease Classification using CNN
📘 Project Overview

This project focuses on the classification of paddy leaf diseases using Convolutional Neural Networks (CNNs). The goal is to automatically identify different types of paddy plant diseases from leaf images, enabling early diagnosis and effective crop management. The work was carried out entirely using a Kaggle notebook and Kaggle’s built-in dataset system.

📂 Dataset

The dataset used in this project was provided by Kaggle through its built-in datasets section. It contains images of paddy leaves categorized into multiple disease types and healthy samples. Each folder in the dataset represents a distinct class of disease.
Typical categories include bacterial leaf blight, brown spot, leaf smut, and normal (healthy) leaves.

The dataset also includes separate folders for training and testing, along with CSV files for labels and submissions.

🧠 Model Description

A Convolutional Neural Network (CNN) was developed to classify the paddy leaf images. CNNs are well-suited for image-based problems as they can automatically extract features such as edges, textures, and patterns from the input images.
The model learns to differentiate between various disease types by training on labeled images of paddy leaves.

The network includes multiple convolutional and pooling layers for feature extraction, followed by dense layers for classification. The model is optimized using a suitable optimizer and evaluated using accuracy as the main performance metric.

⚙ Data Preprocessing

All image data was preprocessed using image rescaling and normalization techniques to ensure uniform input size and improve model performance. The dataset was split into training and validation sets to monitor the model’s generalization capability during training.
Image augmentation was used to enhance the diversity of training samples and prevent overfitting.

🚀 Model Training

The CNN model was trained using the processed images in a Kaggle notebook environment. Training was carried out for several epochs until the model achieved satisfactory accuracy and stability.
Both training and validation accuracy were tracked to ensure balanced performance and to avoid overfitting.

🧾 Model Evaluation

After training, the model was evaluated using a separate test dataset provided by Kaggle. Evaluation metrics included test accuracy and loss.
The results confirmed that the model was effective at distinguishing between healthy and diseased paddy leaves.

📊 Results and Observations

The model achieved strong classification performance on the test data.

It successfully differentiated between multiple disease categories with high accuracy.

The validation curves indicated consistent improvement and stable convergence.

The project demonstrates the potential of deep learning in agriculture for disease monitoring and prevention.

🧩 Tools and Technologies

Programming Language: Python

Framework: TensorFlow and Keras

Platform: Kaggle Notebook

Libraries Used: NumPy, Pandas, Matplotlib, TensorFlow/Keras

Dataset Source: Kaggle built-in dataset system

💡 Future Scope

Implementing transfer learning using pretrained CNN models such as VGG16 or ResNet50 to improve accuracy.

Deploying the trained model as a web or mobile application for farmers and agricultural experts.

Expanding the dataset to include more disease categories and different environmental conditions.

Integrating real-time image capture and prediction through a camera-based system.

🙌 Acknowledgements

This project was made possible using Kaggle’s environment and dataset resources. Special thanks to the Kaggle community and open-source contributors to TensorFlow and Keras for providing tools and datasets that support agricultural innovation.
