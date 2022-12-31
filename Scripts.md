
# Concept
Scripts are the python code that drive the temporal logic for the experiments. They are a set of the high-level step-by-step instructions that call on test script (ts) object, abstraction layers, and other functions to execute the experiment. 

# Architecture
Scripts have several critical structural components that can largely be duplicated from examples in the [SVP Energy Lab Scripts](https://github.com/jayatsandia/svp_energy_lab/tree/master/Scripts).  The elements that may be modified when developing new scripts include: 
* Incorporating different device abstraction layers.  This is done by importing 
    ```
    ```