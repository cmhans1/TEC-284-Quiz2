# TEC-284-Quiz2
Turn on the RGB LED using push buttons
import time
import random
from gpiozero import LED, Button

#Define GPIO pins for LED
redLed = LED(27)
greenLed = LED(17)
blueLed = LED(22)
#Define GPIO pins push buttons
redPushButton = Button(25)  # Adjust pin number if needed
greenPushButton = Button(24)
bluePushButton = Button(23)

def main():
    try:
        #If the red button is pushed
        if redPushButton.is_pressed:
            redLed.on()
        else:
            redLed.off()

        #If the green button is pushed
        if greenPushButton.is_pressed:
            greenLed.on()
        else:
            greenLed.off()

        #If the blue button is pushed
        if bluePushButton.is_pressed:
            blueLed.on()
        else:
            blueLed.off()
    
            
        
    except KeyboardInterrupt: # ... unless you exit with CTRL+C
        print("\nExiting program.")

#Function to turn LEDs off
def ledsOff():
    #Turn off all LEDs.
    redLed.off()
    greenLed.off()
    blueLed.off()
    
if __name__ == "__main__":
    while True:
        main()
