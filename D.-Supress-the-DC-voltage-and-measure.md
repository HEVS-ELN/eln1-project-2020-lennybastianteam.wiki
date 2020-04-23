With the previous step we saw that Vee will always be 1.5V lower than the NewGND. That is not the case for Vcc. Vcc will be equal to Vbat - 1.5V. This causes the square wave that we send to the probe to have a DC offset. Because the probe will slowly be damaged by this offset, we need to get rid of it. We do that with a bit of circuit an operational amplifier and some passive components :

![image](https://user-images.githubusercontent.com/62649434/80100424-3fb6d700-8570-11ea-99af-f9b943ad9d6d.png)

This circuit allows us to supress the DC voltage while keeping the shape of the wave intact. We will use the IC TLV2764 for this part. They are 4 rail-to-rail input/output op-amps that we can supply with our split supply.

We will then be able to determine the impedance by measuring the input and output voltages :

![image](https://user-images.githubusercontent.com/62649434/80100523-5826f180-8570-11ea-9db4-9a1e513b592f.png)

 We will be measuring the voltage of the reference voltage too so we can have the difference between the measure points and the reference ground. The signals Umes Uin and Ugnd will then be directly connected to the analog input pins of our processor.