To supply our probe circuit we need a reference voltage. The voltage of the battery being 0/3[V], the reference voltage has to be in the middle to get a new ground so we can use a dual supply -1.5/+1.5[V].

![image](https://user-images.githubusercontent.com/62649434/78221514-cf162080-74c3-11ea-85f8-c507f98d868e.png)

This something we need is a reference voltage. The input voltage will be the battery 0/3[V] and the output voltage will be 1.5[V]. We choose the ISL21080CIH315Z-TK which gives an output of 1.5[V] with a minimum input voltage of 2.1[V]. The maximum output current is +/-7[mA]. Here is the graph of the delta output voltage in function of the output current for this circuit : 

![image](https://user-images.githubusercontent.com/62649434/78221823-65e2dd00-74c4-11ea-8d25-e0190b093c2b.png)

With this circuit we now have a new ground in the middle of the battery voltage. It will be used for the rest of the circuit like the probe.