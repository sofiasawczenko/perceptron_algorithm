## Perceptron in COBOL

The perceptron is the simplest artificial neural network model, introduced by Frank Rosenblatt in 1957. It was designed for binary classification tasks (e.g. 0 or 1), separating data into two categories using a weighted sum of inputs, a bias term, and an activation function.

Although limited to linearly separable problems, the perceptron was a milestone in the development of modern neural networks and laid the foundation for more advanced models such as multilayer perceptrons.

---

## About  
This project contains a COBOL implementation of a perceptron, applied to the Iris dataset for classification.  

---

## Installation  
Install OpenCOBOL (GnuCOBOL) on your system:  

```bash
sudo apt install open-cobol
```

#### HCompilation
```bash
cobc -x perceptron.cbl
```

#### Usage

Run the program

```bash
./perceptron
```