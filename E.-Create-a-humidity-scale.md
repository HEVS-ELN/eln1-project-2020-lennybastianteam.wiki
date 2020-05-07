Based on the given measures, we can create a scale to tell how wet/dry is our plant at the moment. We have to calculate the amplitude of the signals with this formula :

![image](https://user-images.githubusercontent.com/62649434/81288200-71e23180-9064-11ea-9d6f-08f3ccbf9de7.png)

With i being the number of samples that we use.

The probe impedance will then be calculated with this formula :

![image](https://user-images.githubusercontent.com/62649434/81288466-fdf45900-9064-11ea-9932-fc4e6b9cc4be.png)

We can now scale this impedance on a scale of 1 to 5; 1 being very dry and 5 being very wet. This formula will result the scale number in function of the impedance: 

![image](https://user-images.githubusercontent.com/62649434/81182506-2705e280-8fae-11ea-889a-6fad8c95dde0.png)

This value will then be rounded and if it is lower than 1, it will be set to 1. The result will be saved in memory so we can send it to our phone later.

The curve of this equation is shown here and we can see that it's a pretty good estimation :

![image](https://user-images.githubusercontent.com/62649434/81262234-b8706580-903d-11ea-8e65-3c778e538850.png)