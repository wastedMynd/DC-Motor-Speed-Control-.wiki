# **Analog**

As Barr mentions that Analog speed control output is linearly proportional to its input. “An Analog signal has a continuously varying value, with infinite resolution in both time and magnitude. A nine-volt battery is an example of an Analog device, in that its output voltage is not precisely 9V, changes over time, and can take any real-numbered value. Similarly, the amount of current drawn from a battery is not limited to a finite set of possible values. Analog signals are distinguishable from digital signals because the latter always take values only from a finite set of predetermined possibilities, such as the set {0V, 5V}. Analog voltages and currents can be used to control things directly, like the volume of a car radio. In a simple Analog radio, a knob is connected to a variable resistor. As you turn the knob, the resistance goes up or down. As that happens, the current flowing through the resistor increases or decreases. This changes the amount of current driving the speakers, thus increasing or decreasing the volume. An Analog circuit is one, like the radio, whose output is linearly proportional to its input”.  (Barr, 2001). “Some machines (such as a sewing machine motor) require partial or variable power. In the past, control (such as in a sewing machine foot pedal) was implemented by use of a rheostat connected in series with the motor to adjust the amount of voltage flowing through the motor. It was an inefficient scheme, as this also wasted power as heat in the resistor element of the rheostat, but tolerable because the total power was low”. Rheostats and Potentiometer are in a concept similar, as for are Rheostats they are generally used in high-power situations; or for controlling AC Motor speeds.


# Pulse Width Modulation
Static operation, of a DC Motor uses full speed operation; If less than full-speed operation is intended the switches are controlled in a PWM fashion. A PWM signal has two phases, the ‘on-time’ and the ‘off-time’ in the diagram below:

![](https://github.com/wastedMynd/DC-Motor-Speed-Control-/blob/master/Capture5.PNG)

**Figure 2 PWM signal**

Pulse width modulation; is a method of modulation in which the width or duration of the pulses and duty cycle are varied according to the modulating Analog signal, and each pulse width represents an amplitude value of the Analog signal, “In pulse width modulation (PWM), the width or duration of the pulses and duty cycle are varied according to the modulating Analog signal; each pulse represents a value of the Analog signal. PWM (also known as pulse duration modulation, PDM), is commonly used in control applications. Braking systems, motor speed control, light dimmer, and renewable energy” (Floyd, 2015).

The fact that pulse width modulation is a clever way to use electricity, let's say you want to control the speed of a motor. A resistor could be used but holding back all that power; makes the resistor heat up and generate unwanted heat that means waste in power. That is undesirable, instead to supply full power to the motor; but just in short pulses a motor takes a little bit of time to respond to abrupt changes so by powering it with a pulse wave that switches between say 0 and 12 volts at a fast rate the motor will behave as if it is getting a steady voltage somewhere between 0 and 12 volts. To determine what voltage level the motor is operating in, an amount of time the pulse is on-time versus off-time; this is known as a wave’s duty cycle, we then multiply that amount by the pulses high level, the voltage signal has an average of 6 volts. Specialized chips like 555 timer integrated circuit (IC) convert a DC input voltage into a PWM output signal with a duty cycle proportionate to the DC input voltage level. Changing or modulating the width of the pulses allows for speed to be controlled; without the power loss, observed when controlling the motor speed via a pure resistor circuit with the motor as the load.

An IC like the 555 timer can be used as a pulse generator, configured as an Astable multi-vibrator; “An Astable multi-vibrator is a device that has no stable states; it changes back and forth (oscillates) between two unstable states without any external triggering. The resulting output is typically a square wave that is used as a clock signal in many types of sequential logic circuits. Astable multi-vibrators are also known as pulse oscillators” (Floyd, 2015).

# H-Bridge
In general, an H-bridge is a rather simple circuit, containing four switching elements, with the load at the centre, in an H-like configuration (seen on the figure below):

**Figure 4 H-Bridge circuit**

The switching elements (Q1 to Q4) are usually bipolar or FET transistors, in some high-voltage applications IGBTs. Integrated solutions also exist but whether the switching elements are integrated with their control circuits or not is not relevant for the most part for this discussion. The diodes (D1 to D4) are called catch diodes and are usually of a Schottky type. The top-end of the bridge is connected to a power supply (battery for example) and the bottom-end is grounded. “In general, all four switching elements can be turned on and off independently, though there are some obvious restrictions. Though the load can in theory be anything you want, by far the most pervasive application if H-bridges is with a brushed DC or bipolar stepper motor (steppers need two H-bridges per motor) load.” (Tantos, 2012).

**Figure 5 H-Bridge with PWM**

H Bridge is a circuit used to control the speed and direction of a DC Motor. This circuit drives a motor clockwise / anticlockwise via a pot and reduces the speed to zero when the pot is in mid-position. The current is limited to 200mA and the voltage across the motor is less than 6v, but the circuit shows the principle of Pulse Width Modulation (providing powerful bursts of current to the motor to create a high or low RPM under load) and both forward/ reverse RPM via the H-bridge arrangement.

# Proportional Integral Derivative

The PID control system helps by correcting control errors produced by the DC Motor; the Proportional part of the PID corrects the Present errors, while the Integral part corrects the Past, and Derivative corrects the Future errors(The basic idea behind a PID controller is to read a sensor, then compute the desired actuator output by calculating proportional, integral, and derivative responses and summing those three components to compute the output. (Graham, 2011)); “Proportional-Integral-Derivative (PID) control is the most common control algorithm used in industry and has been universally accepted in industrial control. The popularity of PID controllers can be attributed partly to their robust performance in a wide range of operating conditions and partly to their functional simplicity, which allows engineers to operate them in a simple, straightforward manner. As the name suggests, PID algorithm consists of three basic coefficients; proportional, integral and derivative which are varied to get optimal response” (Graham, 2011).


**Figure 6 Block diagram of a typical closed loop system. (Graham, 2011)**

As, mentioned early this speed control technique achieves speed control through a close loop system configuration, a sensor monitors the Motor provide its output to all the control system speed sections; for speed control corrections (A closed loop control system, is a process of reading sensors to provide constant feedback and calculating the desired actuator output is repeated continuously and at a fixed loop rate as illustrated on figure above).

## Response for each control system in PID:

**Figure 7 Block diagram of a basic PID control algorithm (Graham, 2011)**

### Proportional Response
The proportional component depends only on the difference between the set point and the process variable. This difference is referred to as the Error term. The proportional gain (Kc) determines the ratio of output response to the error signal. For instance, if the error term has a magnitude of 10, a proportional gain of 5 would produce a proportional response of 50. In general, increasing the proportional gain will increase the speed of the control system response. However, if the proportional gain is too large, the process variable will begin to oscillate. If Kc is increased further, the oscillations will become larger and the system will become unstable and may even oscillate out of control.

### Integral Response
The integral component sums the error term over time. The result is that even a small error term will cause the integral component to increase slowly. The integral response will continually increase over time unless the error is zero, so the effect is to drive the Steady-State error to zero. Steady-State error is the final difference between the process variable and set point. A phenomenon called integral windup results when integral action saturates a controller without the controller driving the error signal toward zero.

### Derivative Response
The derivative component causes the output to decrease if the process variable is increasing rapidly. The derivative response is proportional to the rate of change of the process variable. Increasing the derivative time (Td) parameter will cause the control system to react more strongly to changes in the error term and will increase the speed of the overall control system response. Most practical control systems use very small derivative time (Td), because the Derivative Response is highly sensitive to noise in the process variable signal. If the sensor feedback signal is noisy or if the control loop rate is too slow, the derivative response can make the control system unstable.

