Monocular Depth Estimation Model Accuracy Assessment on KITTI Datasets
======================================================================

Overview
--------

This project assesses the accuracy of a monocular depth estimation model using the KITTI dataset. The primary goal is to evaluate the model's performance by processing KITTI's raw drive data, estimating depth for individual vehicles, and visualizing the results. The project includes scripts for data processing, a Jupyter Notebook for evaluation, and the resulting data and plots.

How it Works
------------

The workflow of this project is as follows:

1.  **Data Processing**: The process\_kitti\_drives.py script is used to handle the raw data from the KITTI dataset drives. It prepares the video for the video depth estimation model.
    
2.  **Model Evaluation**: The core evaluation is performed in the per\_car\_eval\_wsl\_final.ipynb Jupyter Notebook. This notebook loads the processed data, runs the monocular depth estimation model, and calculates various accuracy metrics.
    
3.  **Result Visualization**: The notebook generates 2D and 3D plots to visually represent the model's performance. The results, including evaluation metrics per car, are saved to CSV files.
    
4.  **Video Creation**: The frames\_to\_video.py script can be used to compile processed frames into a video, providing a dynamic view of the model's estimations over a sequence.
    

Files in this Project
---------------------

### Codes

*   per\_car\_eval\_wsl\_final.ipynb: A Jupyter Notebook that contains the main code for evaluating the depth estimation model on a per-car basis.
    
*   process\_kitti\_drives.py: A Python script for processing the raw KITTI dataset drives into videos.
    
*   frames\_to\_video.py: A utility script to convert a sequence of image frames into a video file.
    
*   requirements.txt: A text file listing the necessary Python packages to run the project.
    

### Results

*   **CSVs**:
    
    *   depth\_evaluation\_per\_car\_large\_final.csv: Contains the final depth evaluation metrics for each car in a large dataset.
        
    *   depth\_evaluation\_per\_car\_train\_dataset.csv: Contains the depth evaluation metrics for each car in the training dataset.
        
    *   depth\_evaluation\_video\_models.csv: Contains the depth evaluation for video models.
        
*   **Plots**:
    
    *   output\_2d\_final.png: A 2D plot showing the final evaluation results.
        
    *   output\_3d\_final.png & output\_3d\_deg3\_final.png: 3D plots visualizing the depth estimation results.
        
    *   vid\_output\_500\_2d.png & vid\_output\_500\_3d.png: 2D and 3D plots for the video model evaluation.
        

Dependencies
------------

To run this project, you need to install the Python packages listed in the requirements.txt file. You can install them using pip:

Bash

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   pip install -r Codes/requirements.txt   `

Usage
-----

1.  **Setup Environment**: Install all the required packages using the requirements.txt file.
    
2.  **Process Data**: Use the process\_kitti\_drives.py script to preprocess the raw KITTI data.
    
3.  **Run Evaluation**: Open and run the per\_car\_eval\_wsl\_final.ipynb notebook to perform the model evaluation and generate the result plots and CSV files.
    
4.  **Create Video (Optional)**: If you have a sequence of output frames, use the frames\_to\_video.py script to create a video.
