The NRF52810 has a built-on radio transmitter. We will use it to send our data to the smartphone over Bluetooth Low Energy. Once every 10 minutes we will start the advertising so that any phone detecting us will see the measuring probe.

***
Advertising
***
An android phone searchs for new Bluetooth apparels using its low power scan mode which looks like this :

![image](https://user-images.githubusercontent.com/62649434/81293904-5bd96e80-906e-11ea-81c2-8d46051a0104.png)

Our system will advertise itself like this :

![image](https://user-images.githubusercontent.com/62649434/81293946-6eec3e80-906e-11ea-8918-b00bd129cc1b.png)

If we choose an advertising intervall of 100 [ms], the average time that a phone would detect us is 5 [s]. We could then process to send our data to the connected phone.
The current sunk during the 5 seconds of advertisement is 80[uA].

If no phone answers our call after 10 seconds, our system will go back to sleep.
***
Sending datas
***

If a phone responds, our collected datas will then be sent to the phone and then cleared in our memory. If we do one measure every 10 minutes from 7am to 9pm and one measure every hour from 9pm to 7am, this will result to 94 measures every 24h.
The current sunk during this action is 12[nA] during 3.5[ms].