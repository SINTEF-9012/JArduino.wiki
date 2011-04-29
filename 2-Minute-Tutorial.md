# A 2-minute tutorial to get started with JArduino

We have ported some of the examples provided by Arduino. This tutorial describes how to implement the Blink example (see http://www.arduino.cc/en/Tutorial/Blink for the Arduino version) in JArduino.

## Step1: Extend the JArduino abstract class

<pre><code>
import org.sintef.jarduino.JArduino;
public class Blink extends JArduino {
  //Constructor taking a String describing the serial port where the Arduino Board is connected (eg, "COM7")
  public Blink(String port) {
    super(port);
  }
}
</code></pre>

## Step2: Implement the setup method
<pre><code>
	@Override
	protected void setup() {
		// initialize the digital pin as an output.
		// Pin 13 has an LED connected on most Arduino boards:
		pinMode(DigitalPin.PIN_13, PinMode.OUTPUT);
	}
</code></pre>

This code simply sets the pin 13 (connected to a LED) as an output. Note that JArduino relies on enumeration to describe pins, modes, etc. In Arduino you would have to rely on integers... which would allow you to set non-existing pins with non-existing modes... In other words, JArduino is safer and provides better guidance to developpers.

## Step3: Implement the logic
One easy way to implement the logic of your component is to overide the loop method:
<pre><code>
	@Override
	protected void loop() {
		// set the LED on
		digitalWrite(DigitalPin.PIN_10, DigitalState.HIGH); 
		delay(1000); // wait for a second
		 // set the LED off
		digitalWrite(DigitalPin.PIN_10, DigitalState.LOW);
		delay(1000); // wait for a second
	}
</code></pre>

But you can off course define your own methods, specify complex flows that would not fit into the loop, etc.

## Step4: Write a main and enjoy!
<pre><code>
	public static void main(String[] args) {
		JArduino arduino = new Blink("COM21");
		arduino.runArduinoProcess();
	}
</code></pre>

Hopefully, the LED should now blink!


The JArduino team.