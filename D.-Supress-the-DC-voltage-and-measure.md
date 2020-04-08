With the previous step we saw that Vee will always be 1.5V lower than the NewGND. That is not the case for Vcc. Vcc will be equal to Vbat - 1.5V. This causes the square wave that we send to the probe to have a DC offset. Because the probe will slowly be damaged by this offset, we need to get rid of it. We do that with a bit of circuit using operational amplifiers :

![image](https://user-images.githubusercontent.com/62649434/78783274-a5696780-79a3-11ea-88df-73736465a35e.png)

This circuit allows us to supress the DC voltage while keeping the shape of the wave intact. We will use the IC TLV2764 for this part. They are 4 rail-to-rail input/output op-amps that we can supply with our split supply.

We will then be able to determine the impedance by dividing the measured voltage by the current. Both are measured so :

![image](https://user-images.githubusercontent.com/62649434/78783820-88816400-79a4-11ea-9477-2582cac8907f.png)

The signals Umes and Imes will then be directly connected to the analog input pins of our processor.