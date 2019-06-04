# ConvNet outputs constant value after ~2 epochs
I have augmented the CARPK dataset (aug16) and retrained the FCRN-A network, expecting to improve the performance on car counting.
I noticed a weird behavior when the network was trained more than 2 epochs (2 epochs ~ 2*16 initial epochs, because the dataset has been increased 16 times): it outputs a constant value.  

Some details:
- Optimizer: Adam(lr=1e-3);
- Activation function: ReLU; 
- Initializer: He_Normal;

[[images/constant_output.png]]

