With the previous step we saw that Vee will always be 1.5V lower than the NewGND. That is not the case for Vcc. Vcc will be equal to Vbat - 1.5V. This causes the square wave that we send to the probe to have a DC offset. Because the probe will slowly be damaged by this offset, we need to get rid of it. We do that with a bit of circuit an operational amplifier and some passive components :

![image](https://user-images.githubusercontent.com/62649434/80580777-65c6f600-8a0c-11ea-99d1-4e1bc2ef8130.png)

This circuit allows us to supress the DC voltage while keeping the shape of the wave intact. It will then reduce the amplitude (by a gain A = 1 + R4/R5) to +/- 0.2[V]. We will use the IC TLV2764 for this part. They are 4 rail-to-rail input/output op-amps that we can supply with our split supply.

We will then be able to determine the impedance by measuring the input and output voltages.

To measure the voltage and the current in our probe without having influence on the signals, we need an interface between the probe and the GPIO. This interface can be done with some simple op-amp circuit :

![image](https://user-images.githubusercontent.com/62649434/81291133-8c6ad980-9069-11ea-9f9e-4b8e710d0f1b.png)

The signal Umes is measured with a unit gain buffer amplifier which doesn't load the input circuit. The input signal is transfered unaffected to the output. The gain of the 2 amplifiers is 90% of the gain A (= 1 + R4/R5)

We will be measuring the voltage of the reference voltage too so we can have the difference between the measure points and the reference ground. The signals Umes, Uin, Umit and Ugnd will then be directly connected to the analog input pins of our processor.