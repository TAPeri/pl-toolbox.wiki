The Preference Learning Toolbox provides easy access to a collection of preference learning algorithms and the essential steps associated with building predictive models from ordinal data.

# Users
Help on how to use the different elements of this tool are provided within the tool itself. This project is written in Java but uses JavaFX so the minimum Java version required is 7u13.

# Developers

## Adding a new preference learning algorithm

* Extend plt.algorithm.Model: this class is used to query the outputs of a preference model and save it to a file
* Extend plt.algorithm.PLAlgorithm: this class provides basic access to set up and run a training algorithm
* Implement plt.gui.algorithms.GUIconfigurator: this class provides the GUI elements necessary to select the parameters of a preference learning algorithm
* Modify plt.gui.algorithms.SupportedAlgorithms: this class contains the label given to the algorithms on the GUI and connects it to the parameter configuration GUI
