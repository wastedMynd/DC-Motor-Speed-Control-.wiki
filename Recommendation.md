To improve torque control on DC Motor, a technique like Field Oriented Control (FOC) along with the PWM can be utilised; this technique controls the torque by controlling the current. Figure below depicts FOC circuit diagram and shows process steps (in red):


**Figure 11: Field Oriented Control circuit diagram, and process steps**
 
1.      Measure current already flowing in the motor.
2.      Compare the measured current with the desired current and generate an error signal.
 
3.      Amplify the error signal to generate a correction voltage.
To correct the current (when high); adjustments are made to the voltage, by decreasing the voltage; vice versa.
 
4.      Modulate the correction voltage onto the motor terminals.
