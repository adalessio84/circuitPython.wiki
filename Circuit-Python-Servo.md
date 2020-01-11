
## Servo

### Objective
In this assignment we built off the last learning the power of the metro express. We learned how to take the metro some wires and a servo and turn it with the conductivity of our hands. This was very fun and very eye opening assignment because its not something I would have ever though of being possible with the metro express. We leanrd more about PWM.
### Pictures

<img src="media/servo_with_touch_bb.png" width="300px" />

* Credit to [Dr. Shields](https://github.com/DoctorShields/CircuitPython)

```python
# create a PWMOut object on Pin A2.
pwm = pulseio.PWMOut(board.D13)
duty_cycle=2 ** 15, frequency=50)

# Create a servo object, my_servo.
my_servo = servo.Servo(pwm)
```
* This code snippet gives you a start to making the servo rotate. Next, you just need angles and degrees to make it turn.

### Problems
I had problems getting the servo to turn but after I got to turn it was pretty easy from there and I was able to complete the assignment.
#### What I Learned!
I learned how to use code to make a servo spin from a pwm Input. I also learned how to wire a servo up to a metro and how to use touch.
