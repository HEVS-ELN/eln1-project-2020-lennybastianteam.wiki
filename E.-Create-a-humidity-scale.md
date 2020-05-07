Based on the given measures, we can create a scale to tell how wet/dry is our plant at the moment. The probe impedance will be calculated with this formula :

![image](https://user-images.githubusercontent.com/62649434/81175702-413ac300-8fa4-11ea-98ce-2322f874b154.png)

We can now scale this impedance on a scale of 1 to 5; 1 being very dry and 5 being very wet. This formula will result the scale number in function of the impedance: 

![image](https://user-images.githubusercontent.com/62649434/81182506-2705e280-8fae-11ea-889a-6fad8c95dde0.png)

This value will then be rounded and if it is lower than 1, it will be set to 1. The result will be saved in memory so we can send it to our phone later.

The curve of this equation is shown here and we can see that it's a pretty good estimation :

![image](https://user-images.githubusercontent.com/62649434/81262234-b8706580-903d-11ea-8e65-3c778e538850.png)