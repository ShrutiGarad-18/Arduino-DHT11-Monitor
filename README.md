# Arduino DHT11 Temperature & Humidity Monitoring

This project reads real-time temperature and humidity values using a **DHT11 sensor** and displays the output on the **Arduino Serial Monitor**. It demonstrates sensor interfacing and environmental data acquisition in an embedded system.

## Hardware Components

- Arduino Uno / Nano / Mega  
- DHT11 Temperature + Humidity Sensor  
- Jumper Wires  
- (Optional) 10K resistor for stabilization  

## Circuit Connections

 DHT11 Pin  Arduino Pin 
-----------------------
 VCC         5V          
 GND         GND         
 Data        D2          

## Library Required

Install via Arduino IDE Library Manager:

- **DHT sensor library by Adafruit**

## How to Run

1. Connect the DHT11 as per circuit table.  
2. Open Arduino IDE → New Sketch.  
3. Paste code from `dht11_monitor.ino`.  
4. Select correct **Board** and **COM Port**.  
5. Upload the code.  
6. Open **Serial Monitor** at 9600 baud to see readings.  

## Future Enhancements

- Show data on LCD/OLED.  
- Log data to SD card or cloud.  
- Add alarm if temperature crosses threshold.  
