When no measure is being taken, we can shut the power of the measure circuit down so it won't sink any more current. We do that with a P-MOSFET used as a switch :

![image](https://user-images.githubusercontent.com/62649434/81174360-ff108200-8fa1-11ea-85fd-69eadcb273e0.png)

With the given input (blue), this circuits outputs this signal (green) :

![image](https://user-images.githubusercontent.com/62649434/81174526-51ea3980-8fa2-11ea-9db1-1397cb353ba5.png)

Note : The output signal is the inverse of the input signal. This has to be taken in consideration when writing the code that will be programmed in the processor.