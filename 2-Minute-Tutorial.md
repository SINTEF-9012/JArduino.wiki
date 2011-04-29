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
		pinMode(DigitalPin.PIN_10, PinMode.OUTPUT);
	}
</code></pre>

Note that JArduino relies on enumeration to describe pins, modes, etc. In Arduino you would have to rely on integers... which would allow you to set non-existing pins with non-existing modes...
