Data Generation is performed using the data_generator.py file.

Parameters to alter in the generation:

Physical system parameters:
        alpha : float, linear stiffness
        beta  : float, non linearity in the restoring force
        gamma : float, amplitude of the periodic driving force
        delta : float, amount of damping
        omega : float, angular frequency of the periodic driving force

Training Parameters:
        num_samples : int, number of training samples to be generated


Make sure to change the "suffix" of the training output to avoid overwriting generated data.