**Handwritten Digit Recognition Using Machine Learning and Deep Learning**

**Project Overview:**

This project builds a handwritten digit recognition system that
classifies grayscale images of digits from **0 to 9**. It uses the
**MNIST dataset** and compares traditional machine learning algorithms
with a Convolutional Neural Network (CNN).

**Dataset:**

The project uses the MNIST handwritten digit dataset, which contains: -
**60,000** training images - **10,000** testing images - Grayscale
images of size ****28 × 28** pixels - 10 classes**, representing digits
0--9.

**The dataset is loaded directly through:**

from tensorflow.keras.datasets import mnist

(x_train, y_train), (x_test, y_test) = mnist.load_data()

**Models Implemented:**

This notebook trains and evaluates the following models: - **K-Nearest
Neighbors (KNN) - Support Vector Machine (SVM)** with an RBF
kernel - **Random Forest - Convolutional Neural Network (CNN).**

**Project Workflow:**

**1.** Import the required Python libraries.

**2.** Load the MNIST dataset.

**3.** Perform exploratory data analysis and visualize digit samples.

**4.** Examine pixel intensities and average digit images.

**5.** Preprocess the images by normalizing pixel values and reshaping them
   for the models.
   
**6.** Train and evaluate KNN, SVM, and Random Forest.

**7.** Build, train, and evaluate a CNN.

**8.** Compare model performance using accuracy, macro precision, macro
   recall, and macro F1-score.
   
**9.** Review the CNN classification report and confusion matrix.

**10.** Test a prediction function on a sample handwritten digit.

**11.** Save the trained CNN model.

**Technologies and Libraries:**

- Python.
- NumPy.
- Pandas.
- Matplotlib.
- Seaborn.
- Scikit-learn.
- TensorFlow / Keras.

**Conclusion:**

This project demonstrates an end-to-end image classification workflow
for handwritten digit recognition. It provides a comparison between
classical machine learning methods and a CNN, along with visual and
metric-based evaluation of their performance.


