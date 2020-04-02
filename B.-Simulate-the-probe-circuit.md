To continue, we will simulated the probe circuit on LTSpice. Here is the schematic : 

![image](https://user-images.githubusercontent.com/62649434/78218866-cc64fc80-74be-11ea-8255-f991af2558f9.png)

We choose an input frequency of 5[kHz] and the value for the R1 resistor of 5[kOhm].

Here are Rpr and Cpr for the chosen input frequency :

![image](https://user-images.githubusercontent.com/62649434/78218669-75f7be00-74be-11ea-84a2-3700635abc4b.png)

Here are the results of the simulation : 

![image](https://user-images.githubusercontent.com/62649434/78218933-e9013480-74be-11ea-9d19-1eaada1b4149.png)

We can now export the 5 traces of the simulated output and plot them in MATLAB giving us these results : 

![image](https://user-images.githubusercontent.com/62649434/78219164-4301fa00-74bf-11ea-88e0-0dfc71a2c83a.png)

We can now ask for a measure on the real probe and compare the measured and simulated results.