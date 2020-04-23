The circuit will be powered by a battery. This means that we have to determine how much current is used to calculate the life time of the battery.

The processor does a measure every 10 minutes and asks if someone is nearby to send the data. It will then go in sleep mode and the measuring part of the circuit will be shut down. (*During nighttime, the measure will be taken every hour only because people usually sleep in this time. This will be done with the help of the RTC (Real Time Clock)*)

Everything uses current to function so we have to see how much current every part sinks :

![image](https://user-images.githubusercontent.com/62649434/80102647-590d5280-8573-11ea-9905-654c7ac0c2db.png)

Everyone of this tasks will be done once every 10 minutes(*in the day and once every hour in the night*). This gives us an average current of 432.558[uA] (*in the day and 432.509[uA] in the night*). With a battery of 150[mAh]. The battery will last 14[days]10[h]46[mins].