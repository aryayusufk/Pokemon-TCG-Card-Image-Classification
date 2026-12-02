# Pokémon TCG Card Image Classification

A Pokémon Trading Card Game (TCG) image classification project developed using Python, TensorFlow, and Keras. This project explores the application of Machine Learning and Computer Vision techniques to classify Pokémon trading cards from image data. It also includes a Streamlit-based application interface for image interaction, supported by image preprocessing and cropping functionality.

## Features

- **Pokémon Card Image Classification** — Applies a trained Machine Learning model to classify Pokémon TCG card images.
- **Image Preprocessing** — Processes image data into a suitable format for model prediction.
- **Interactive Image Cropping** — Uses Streamlit Cropper to support image cropping and adjustment.
- **Deep Learning Model** — Utilizes TensorFlow and Keras for developing and managing image classification models.
- **Dataset Management** — Organizes image datasets and supports dataset splitting for machine learning workflows.
- **Model Management** — Stores trained model files for classification and inference purposes.
- **Data Visualization** — Uses Matplotlib to visualize data and support model experimentation.
- **Web Application Interface** — Utilizes Streamlit to provide an interactive application environment.

## Technologies Used

- **Python** — Main programming language.
- **TensorFlow** — Deep learning framework for model development and image classification.
- **Keras** — High-level API for building and training neural network models.
- **NumPy** — Handles numerical computations and array operations.
- **Pandas** — Supports data manipulation and analysis.
- **Matplotlib** — Creates visualizations for data exploration and model analysis.
- **Scikit-learn** — Provides machine learning utilities and evaluation tools.
- **Streamlit** — Builds the interactive web application interface.
- **Streamlit Cropper** — Provides image cropping functionality within the Streamlit application.
- **Pillow (PIL)** — Handles image loading and processing.
- **Split Folders** — Supports splitting image datasets into separate directories.

## Machine Learning Concepts

This project demonstrates several fundamental Machine Learning and Computer Vision concepts:

- Python Programming
- Image Processing
- Image Preprocessing
- Image Classification
- Machine Learning
- Deep Learning
- Artificial Neural Networks
- TensorFlow and Keras
- Dataset Organization
- Training and Testing Data Splitting
- Model Training
- Model Evaluation
- Data Visualization
- Model Inference
- Interactive Web Application Development

## Project Components

The repository is organized into several components:

### 1. Application (`app/`)

Contains the application-related components responsible for providing the user interface and supporting image classification workflows.

### 2. Assets (`assets/`)

Contains supporting assets and resources used throughout the project.

### 3. Models (`models/`)

Stores machine learning model files used for image classification and model inference.

### 4. Notebooks (`notebooks/`)

Contains Jupyter Notebook files for experimentation, data exploration, and model development.

### 5. Reports (`reports/`)

Contains project documentation, reports, and supporting analysis.

### 6. Source Code (`src/`)

Contains the project's source code and supporting implementation files.

## Getting Started

### Prerequisites

To install and run this project, you need:

- Python 3.9 or a compatible Python version.
- pip (Python package installer).
- A code editor such as Visual Studio Code (optional).
- A modern web browser for accessing the Streamlit application.

### Installation

1. Clone this repository:

```bash
git clone https://github.com/aryayusufk/Pokemon-TCG-Card-Image-Classification.git
```

2. Navigate to the project directory:

```bash
cd Pokemon-TCG-Card-Image-Classification
```

3. Create a virtual environment:

```bash
python -m venv venv
```

4. Activate the virtual environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

5. Install the required dependencies:

```bash
pip install -r requirements.txt
```

6. Run the Streamlit application:

```bash
streamlit run app/<application_entry_file>.py
```

Replace `<application_entry_file>.py` with the actual Streamlit application entry-point filename in the `app/` directory.

## Machine Learning Workflow

The general image classification workflow consists of the following stages:

1. Prepare and organize Pokémon TCG image datasets.
2. Split the dataset into training and testing directories.
3. Load and preprocess image data.
4. Develop and train the image classification model using TensorFlow and Keras.
5. Evaluate the model using appropriate evaluation methods.
6. Save the trained model for future inference.
7. Load the trained model into the application.
8. Provide an image through the application interface.
9. Process the image and generate a classification prediction.

## Project Structure

```text
Pokemon-TCG-Card-Image-Classification/
│
├── app/
│
├── assets/
│
├── models/
│
├── notebooks/
│
├── reports/
│
├── src/
│
├── .gitignore
│
├── requirements.txt
│
└── README.md
```

## Project Information

- **Project Type:** Machine Learning / Computer Vision Project
- **Project Name:** Pokémon TCG Card Image Classification
- **Programming Language:** Python
- **Machine Learning Framework:** TensorFlow and Keras
- **Application Framework:** Streamlit
- **Application Type:** Interactive Web Application
- **Project Focus:** Image Classification, Deep Learning, Image Processing, and Model Development

## License

No license has currently been specified for this project. Please refer to the repository owner for usage and distribution permissions.
