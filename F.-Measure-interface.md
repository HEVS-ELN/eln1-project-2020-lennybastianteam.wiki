To meaasure the voltage and the current in our probe without having influence on the signals, we need an interface between the probe and the GPIO. This interface can be done with some simple op-amp circuit :

![image](https://user-images.githubusercontent.com/62649434/79974845-4a06a180-849a-11ea-8f41-0d596a134ffb.png)

We measure the current with a differential amplifier with a gain of 1 so the signal Imes is equal to Uin-Umes.

The signal Umes is measured with a unit gain buffer amplifier which doesn't load the input circuit. The input signal is transfered unaffected to the output.