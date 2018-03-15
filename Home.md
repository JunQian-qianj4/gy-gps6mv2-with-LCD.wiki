Welcome to the GPS-gy-gps6mv2-with-LCD wiki!

# WHAT IS GPS?
GPS is standard for Global Positioning System. It use 24 positioning satellites to help people locate and navigation.  This is a project started by US government since 1958. In 1964, the whole project had been finished build.  It gives a low cost, high accuracy 3 dimension with speed and time navigation information. How does GPS work is calculate the distance between satellites and users,  and then based on multiple satellites location, calculate the user's location. 

# This GPS is the one prepared for DIY a drone. Because it does not required working in the room, so the problem for this GPS can't working in the room been ignored. 
The purpose of this project is use the GPS chip gy-gps6mv2 to receive the GPS signal, and then printout the speed in kilometers per hour, the longitude, the latitude and the altitude. All of these are readable on the Arduino Serial Monitor and it will also be print on the LCD. On LCD, because the LCD have limited space, so it will auto scrolling to left digits by digits. Each shift have a 500(ms) delay.

# There are three steps to create this project. 
1). Set up the GPS and test is working. The gy-gps6mv2 GPS module have two separate parts. An u-blox NEO-6M GY-GPS6MV2 GPS module with on board EEPROM and a GPS antenna. For set up the GPS, follow this link: 
[GPS setup](https://forum.arduino.cc/index.php?topic=507489.0)

(PS: The code there is using the default GPS library, but this project is using <TinyGPS++.h> library.)

On the chip. Four connections. 

VCC: connect to 5V power in Arduino.

GND: connect to Arduino ground line. 

RX: GPS signal receive port, connect to Arduino PIN 4.

TX: GPS transmit data prot, connect to Arduino PIN 3.

2). Connect the LCD. To set LDC, follow this link: [LCD setup](https://www.arduino.cc/en/Tutorial/HelloWorld) 

The pins: 

VSS: Connect to ground.

VDD: 5V power.

V0: Connect with a 10k ohm potentiometer.

RS: PIN 8.

RW: Ground.

E:  PIN 9.

D4: PIN 10.

D5: PIN 11.

D6: PIN 12.

D7: PIN 13.

A: connect 220 ohm resistor to ground.

K: To ground.


3). Write the code: link for Jump to the code: [Code](https://github.com/Junqian1996/gy-gps6mv2-with-LCD)


# How does it work?

There is a default GPS library people can use, but this one is not easy to write and funcitonal. So i did some research, and use a library called <TinyGPS++.h>. There is a youtube video, as my reference, the link is: [library use](https://www.youtube.com/watch?v=09sNLmoJ3HI&t=475s). For further study, the full class description is here: [<TinyGPS++.h>](http://arduiniana.org/libraries/tinygpsplus/). 
# Some issues.

As been noticed before, One of the issue is this GPS antenna does not receive good data in the room. The signal received in room is very unstable. And also, when running the program, it actually takes a while to receive the data and report to the Arduino.

# Reference code: 

SoftwareSerial ss(4, 3);

void loop()

{

  while (ss.available() > 0)

    gps.encode(ss.read);

if (gps.location.isUpdated())

  {

    Serial.print("LAT="); Serial.print(gps.location.lat(), 6);

    Serial.print("LNG="); Serial.println(gps.location.lng(), 6);

  }

} // end loop()



