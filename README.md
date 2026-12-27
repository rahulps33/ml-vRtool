# ml-vRtool
### Verification Tool for Machine Learning Models in R

**Master's Thesis – TU Dortmund University**

ml-vRtool is an R-oriented tool for verifying the robustness of machine learning classification models. It focuses on **ε-robustness**, which checks whether a model's prediction remains unchanged when its input is subjected to small perturbations within a specified ε-bound.

The tool bridges the gap between machine learning development in R and formal verification techniques by integrating SMT-based verification methods. It supports decision trees, random forests, linear support vector machines, and neural networks through dedicated solver integrations.

## Overview
There's a critical need for accessible and comprehensive machine learning model verification tools, especially for R-using researchers. Existing verification techniques, largely implemented in Python and C++, often have limitations in accessibility and scope, particularly beyond neural networks. Our work addresses this gap by introducing a tool specifically tailored for R users, offering robust verification capabilities across diverse machine learning models.


## Verification Approach

The core focus of ml-vRtool lies in verifying the robustness property, specifically targeting ε-robustness. This is achieved through the application of deductive verification techniques. Machine learning models are encoded in conjunction with the negation of the intended robustness property, establishing constraints within theories of linear real arithmetic. This approach effectively reduces the verification problem into a constraint satisfiability problem. To address this, ml-vRtool leverages satisfiability modulo theories (SMT) solvers.

- **Z3 Theorem Prover:** An SMT solver integrated and tailored within ml-vRtool to handle the verification of machine learning models. 

- **Marabou Integration for Neural Networks:** For neural network models, ml-vRtool converts them into the ONNX (Open Neural Network Exchange) format. This standard format enables compatibility with various state-of-the-art verification tools. Marabou, an SMT-based tool specialized in verifying neural network models, is integrated within ml-vRtool to effectively handle and verify these complex models.

By employing these solvers, ml-vRtool offers a robust means to verify the ε-robustness property across a range of machine learning models supported by the tool.

## Supported Machine Learning (ML) Models and Libraries
ml-vRtool provides support for various machine learning classification models using specific libraries in R:

| Model | R Library | Verification Tool |
|---|---|---|
| Decision Tree | `rpart` | Z3 |
| Random Forest | `randomForest` | Z3 |
| Binary Linear SVM | `kernlab` | Z3 |
| Multiclass Linear SVM | `kernlab` | Z3 |
| Neural Network | `keras` | Marabou |

## Usage

To utilize ml-vRtool for verifying machine learning models in R, follow these steps:

1. **Clone the Repository**: 
   ```bash
   git clone https://github.com/rahulps33/ml-vRtool.git
   ```
   
2. **Open the Project**: 
   - Open the project using RStudio by navigating to the cloned directory and opening `ml-vRtool.Rproj`.
   - Alternatively, double-click on `ml-vRtool.Rproj` to open it with RStudio.

3. **Example Usage**:

   For a detailed example of how to use ml-vRtool, refer to the `example.R` file in this repository. Here's a brief overview:

    - **Installing Requirements for ML Solvers**:

      The required R packages and Python dependencies for decision tree, random forest, and SVM verification can be installed by running:

      ```R
      source("requirements/requirements_ml.R")
      ```

      This script installs the required R packages and creates a Python virtual environment with the dependencies needed for Z3-based verification.

      **R packages:**
      - `rpart.plot`
      - `reticulate`
      - `inTrees`
      - `caTools`
      - `randomForest`
      - `kernlab`

      **Python packages:**
      - `z3-solver`
      - `numpy`
      - `pandas`

   - **Verifying ML Models**:

     For decision tree, random forests, and SVM models, utilize the solver scripts provided in the `ml_solvers` directory as exemplified in the `example.R` file.

     **Decision Tree:**

     ```R
     # Run the decision tree solver code
     source("ml_solvers/dt_solver.R")
     # Call the function for decision tree solver
     dt_solver_r(model, ref_input, epsilon)
     ```
     Parameters:
     - `model`: Corresponding trained machine learning model
     - `ref_input`: A 1-row dataframe with features i.e., the reference input and its corresponding class (class should be the last column). For example:
       ```R
       iris[1,]
           Sepal.Length Sepal.Width Petal.Length Petal.Width Species
       1       5.1          3.5         1.4          0.2     setosa

       ```
     - `epsilon`: User-defined perturbation bound used to verify the ε-robustness of the provided reference input.

      **Random Forest:**

      ```R
      source("ml_solvers/rf_solver.R")
      rf_solver_r(model, ref_input, epsilon)
      ```
      
      **Binary SVM:**

      ```R
      source("ml_solvers/svm_solver.R")
      svmbin_solver_r(model, ref_input, epsilon)
      ```

      **Multiclass SVM:**

      ```R
      source("ml_solvers/svm_solver.R")
      svm_solver_r(model, ref_input, epsilon)
      ```

      **Parameters:**

      - `model`: Trained SVM classification model created using the `kernlab` package.
      - `ref_input`: A one-row dataframe containing the reference input and its corresponding class label.
      - `epsilon`: User-defined perturbation bound used to verify the ε-robustness of the reference input.

      **Note:** The binary SVM solver is used for binary classification, while the multiclass SVM solver supports multiclass classification.

   - **Installing Requirements for NN Solvers**:
     
     Neural network verification requires additional dependencies beyond those used for Z3-based verification.

     1. Activate the Python environment that will be used for neural network model conversion and verification. For example:

       ```R
       use_virtualenv("r-keras")
       ```
       Ensure that this environment has TensorFlow and Keras installed.

     2. Install the required Python packages in the activated environment:

       ```R
       py_install(c("onnx", "tf2onnx", "h5py", "onnxruntime"))
       ```
      3. Install Marabou by following the instructions in the official [Marabou repository](https://github.com/NeuralNetworkVerification/Marabou).

      **Note:** Ensure that the Python environment configured through `reticulate` is the same environment used by the neural network conversion and verification scripts. The neural network dependencies are not installed by `requirements/requirements_ml.R`.

      The Marabou integration currently supports Linux and macOS, as described in the project documentation.
       
   - **Verifying Neural Network Models**:
   
      To run the neural network verification solver, use:

       ```R
       source("nn_solvers/nn_solver.R")
       marabou_solver_r(model, epsilon, image, correct_class)
       ```

       For neural network models, different considerations apply compared to other models. Ensure that the input matches the model's expected shape, especially when dealing with images. For example, an MNIST image should match the input dimensions expected by the trained model (typically 28 × 28 pixels).

      **Parameters:**
        - `model`: Trained Keras neural network model.
        - `epsilon`: User-defined perturbation bound for verifying ε-robustness.
        - `image`: Reference input supplied to the neural network. Ensure it matches the model's expected input shape.
        - `correct_class`: Class label corresponding to the reference input.

## Thesis and Research Documentation

This project was developed as part of my Master's thesis in Data Science at TU Dortmund University.

The following documents provide further details about the research, theoretical foundations, verification techniques, implementation, and experimental results.

- **Master's Thesis:** [Verification of Machine Learning Methods and Neural Networks in R](docs/masters_thesis.pdf)
- **Thesis Presentation:** [View Presentation](docs/thesis_presentation.pdf)

## Contribution

Contributions to ml-vRtool are welcome! Feel free to submit issues, feature requests, or pull requests. Help us improve and expand the capabilities of this verification tool to serve the community better.


## Acknowledgments

Special thanks to the contributors and supporters of ml-vRtool for their valuable input and efforts in making this tool accessible and efficient for R-using researchers.

**Note:** This tool is a work-in-progress and may have limitations or ongoing developments. Your feedback and contributions are highly appreciated!
