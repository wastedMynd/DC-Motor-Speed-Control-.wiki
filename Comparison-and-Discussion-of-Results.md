## Comparison 
## Discussion of Results
This section discusses the results obtained when simulating the PWM circuit referenced on the simulation model on figure 8.

**Table 5: Simulation measured readings**

That circuit achieved the operation of controlling the speed by varying the period the DC Motor gets its source voltage; in other words, the load (DC Motor) will expect a pulsating source voltage within a varied interval of time (this is unknown as the duty cycle). This speed controller delivered up to 30 amps and controlled the DC Motor from 5% to 95%.It was observed that the dependent variable(the frequency delivered to  the load), remained constant at 1.02Hz; as the dial knob(attached to a 100kΩ potentiometer) was adjusted from 0-100%, the timing RC component attached to the 555 Timer IC produced an output frequency above 1 cycle per second (1Hz), thus allowing the load to oscillate ON and OFF at a constant output voltage of 5V. The DC motor behaves somewhat like a low pass filter with cutoff frequency.


fc = 1/2πλ

**Equation 1: Cutoff frequency equation of a low pass filter**


Where λ is the motor's time constant. So as long as your frequency is beyond the cutoff, the motor will only see the DC part or the average of the PWM signal and have a speed in concordance with the PWM duty cycle.



