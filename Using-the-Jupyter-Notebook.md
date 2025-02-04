# Using the Jupyter Notebook

In order to complete the 3 protein separation assignment, you need to interact with the provided Jupyter Notebook. This page contains detailed instructions on how to use the Jupyter Notebook.

For RPI students, you have been given information to access the JupyterHub that has been set up for this class. We are using JupyterHub because it allows us to run the CADET simulation without needing to download any software. However, it is possible to install and use CADET on your own computer. More information about the CADET software can be found here: https://cadet.github.io/master/index.html

After logging in to the JupyterHub (or in Jupyter Lab or Jupyter Notebook), you should see the file browser on the left side of the screen. The file called three_protein_separation.ipynb is the Jupyter Notebook file you will use to run the CADET simulations for the assignment.

Note: you may or may not see a model.h5 file. It will appear after you run the CADET simulation. You do not need to do anything with this file.

Click on three_protein_separation.ipynb in the file browser to open it. The file already contains all the information necessary to run the model, but you will need to modify certain parameters to achieve the goal in the homework.

First, make sure the top right corner of the window shows “Cadet Kernel”. If it shows something else, click on the words and select “Cadet Kernel” from the drop down menu.

<img width="280" alt="image" src="https://github.com/user-attachments/assets/0b2edd49-e00e-45ac-8439-951ed932e06d" />

To check that everything is working correctly, press the double arrow button near the top of the window. This runs the whole Notebook all the way through.

<img width="438" alt="image" src="https://github.com/user-attachments/assets/f589f78e-650b-4219-b648-41206842c83a" />

Then, scroll down to the bottom of the Notebook. If everything ran correctly, you will see the words “Simulation Running!” printed at the bottom of the Notebook while the simulation is running, and when it is finished a table and chromatogram plot will also appear. It should take the simulation about 1 minute to run, though this can vary depending on the parameters of the simulation.

<img width="612" alt="image" src="https://github.com/user-attachments/assets/814d9472-ca26-42a1-b7dd-2c37a2861d2c" />

Once you have verified that the simulation is working correctly, you can change parameters to see how this will affect the simulated chromatography run. The only parameters that you will need to vary for the homework assignment are the salt concentrations, step lengths, and fractionation cutoff. You will find these if you scroll up slightly from the bottom of the Notebook.

These are the only parameters that you need to change for the homework assignment, but as you can see there are many more. These include the residence time, isotherm parameters, protein concentrations and molecular weights, and column dimensions. While these are already set to the correct values for the homework assignment, you can experiment with them to see how they affect the simulation.