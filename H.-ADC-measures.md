The signals Umes, Uin, Umit and Ugnd will be measured through the ADC of our processor (NRF52810).
The ADC of this processor functions in scan mode. We will use a sample frequency of 100[kHz] to do 64 measures on the two signals Umes and Uin. We will generate the square input signal and wait 8[ms] before taking measures to insure that the output has stabilised. The measure will then last 2 [ms].

The maximum signal voltage is 3.3 [V] and its frequency 5[kHz]. The ADC has a 12 bits resolution but the 3 LSBs contain only noise and will be ignored leaving us with a 9 bits resolution.

Here is the simulated results :

![image](https://user-images.githubusercontent.com/62649434/81268756-a47e3100-9048-11ea-9623-b716e89f550a.png)