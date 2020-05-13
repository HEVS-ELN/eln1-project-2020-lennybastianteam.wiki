To continue, we will simulated the probe circuit on LTSpice. Here is the schematic : 

![image](https://user-images.githubusercontent.com/62649434/78218866-cc64fc80-74be-11ea-8255-f991af2558f9.png)

We choose an input frequency of 5[kHz] and the value for the R1 resistor of 5[kOhm].

Here are Rpr and Cpr for the chosen input frequency :

![image](https://user-images.githubusercontent.com/62649434/78218669-75f7be00-74be-11ea-84a2-3700635abc4b.png)

![image](https://user-images.githubusercontent.com/62649434/81805184-ad747400-951a-11ea-9dea-fe93f841df9c.png)

Here are the results of the simulation : 

Voltage :
![image](https://user-images.githubusercontent.com/62649434/78218933-e9013480-74be-11ea-9d19-1eaada1b4149.png)

Current :
![image](https://user-images.githubusercontent.com/62649434/78254078-a9097400-74f5-11ea-8de5-d48f5988580a.png)

We can now export the 5 traces of the simulated output and plot them in MATLAB giving us these results : 

![image](https://user-images.githubusercontent.com/62649434/78254209-dc4c0300-74f5-11ea-8d4c-87aff9d86d3f.png)

The impedance of the probe can now be calculated with Z = U/I. Here is the graph of the calculated impedance :

![image](https://user-images.githubusercontent.com/62649434/78254326-0998b100-74f6-11ea-96f5-629a90107748.png)

We can already compare the value of the calculated impedance with Rpr :

Rpr : 
![image](https://user-images.githubusercontent.com/62649434/78255685-f090ff80-74f7-11ea-859c-876468b36b1d.png)

Calculated impedance :

1: 481,8 kOhm    2: 15,96 kOhm    3: 7,076 kOhm    4: 4,206 kOhm    5: 565 Ohm

We can now ask for a measure on the real probe and compare the measured and simulated results.