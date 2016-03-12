Below is the code for the Drinkability Estimator. It starts with a simple temperature display sketch, to which I have added a temperature comparison using a second TMP36 sensor and a new function that uses inputs from the two sensors to solve Newton's Law of Cooling. The drink temperature and an estimate of the time until a drink will reach the optimal drinking temperature of 136F are then printed to the LCD Screen.

`#include <LiquidCrystal.h>`  
`#include <math.h>`  
`#define aref_voltage 3.3`  


`LiquidCrystal lcd(12, 11, 5, 4, 3, 2);`  
 
`int tempPinAir = 1;        //the analog pin the TMP36's Vout (sense) pin is connected to`  
                        `//the resolution is 10 mV / degree centigrade with a`  
                        `//500 mV offset to allow for negative temperatures`  
`int tempPinDrink = 2;`  
`int tempReadingAir;        // the analog reading from the sensor`  
`int tempReadingDrink;`  
`const float T0 = fahrenheit(analogRead(tempPinDrink));    //initialize T0 with first read of drink temp`  
`const float airTemp = fahrenheit(analogRead(tempPinAir)); //treat air temperature as constant`  
`int optimalTemp = 136;    // 136F is the optimal drinking temperature`  
`int unsafeTemp = 160;     //drinking beverages above 160F can cause scalding or burning`  
`float timeToOptimal;`  
 
`void setup(void) {`  
  `Serial.begin(9600);`   
  `analogReference(EXTERNAL);`  
  `lcd.begin(16, 2);`  
  `lcd.display();`  
`}`  
   
   
`void loop(void) {`  
  
  `//tempReadingAir = analogRead(tempPinAir);`  
    
  `/*tempReadingDrink = analogRead(tempPinDrink);`  
  `const T0 = tempReadingDrink;*/`  
    
  `Serial.print("Air temp reading = ");`  
  `Serial.print(tempReadingAir);     // the raw analog reading`  
   
  `// converting that reading to voltage, which is based off the reference voltage`  
  `float voltageAir = tempReadingAir * aref_voltage;`  
  `voltageAir /= 1024.0;`  
  `float voltageDrink = tempReadingDrink * aref_voltage;`  
  `voltageDrink /= 1024.0;`   
   
  `// print out the voltage`  
  `Serial.print(" - ");`  
  `Serial.print(voltageAir); Serial.println(" volts");`  
   
  `// now print out the temperature`  
  `float temperatureCAir = (voltageAir - 0.5) * 100 ;  //converting from 10 mv per degree wit 500 mV offset`  
                                               `//to degrees ((volatge - 500mV) times 100)`  
  `float temperatureCDrink  = (voltageDrink - 0.5) * 100;`  
  `Serial.print(temperatureCAir); Serial.println(" degrees C");`  
   
  `// now convert to Fahrenheight`  
  `//airTemp = (temperatureCAir * 9.0 / 5.0) + 32.0;`  
  `float temperatureFDrink = (temperatureCDrink * 9.0 / 5.0) + 32.0;`  
  `Serial.print("The air temperature is "); Serial.print(airTemp); Serial.println(" degrees F");`  
  `Serial.print("Your beverage temperature is "); Serial.print(temperatureFDrink); Serial.println(" degrees F");`  
  
  `timeToOptimal = newton(T0, airTemp) - (millis() / 1000.0);    //time to optimal temp is optimal time minus current time`  
  
  `if (temperatureFDrink > unsafeTemp) {`  
    `Serial.print("Unsafe to drink! ");`  
    `Serial.print("Wait "); Serial.print(timeToOptimal); Serial.print(" seconds for best temperature.");`  
      
    `lcd.print("Unsafe to drink! ");`  
    `lcd.print("Wait "); lcd.print(timeToOptimal); lcd.print(" seconds for best temperature.");`  
  `}`  
  `else {`  
    `Serial.print("Wait "); Serial.print(timeToOptimal); Serial.print(" seconds for best temperature.");`  
      
    `lcd.print("Wait "); lcd.print(timeToOptimal); lcd.print(" seconds for best temperature.");`  
  `}`  
  
   
  `delay(1000);`  
`}`  
  
`float newton(float T0, float airTemp) {`  
  `const int TcalAnalog = analogRead(tempPinDrink);`  
  `int calTime = 20;    //20 seconds for calibration`   
  `float TcalVoltage = TcalAnalog * aref_voltage;`  
  `TcalVoltage /= 1024.0;`  
  `float TcalC = (TcalVoltage - .5) * 100;`  
  `float TcalF = (TcalC * 9.0/5.0) + 32.0;`  
  `float k = - log((TcalF - airTemp)/(T0 - airTemp)) / calTime;`  
  `float optimalTime = - log((136 - airTemp)/(T0 - airTemp)) / k;`  
  `return optimalTime;`  
`}`  

`float fahrenheit(int analog) {    //converts analog input from temp sensor to degrees F`  
  `float voltage = analog * aref_voltage;`  
  `voltage /= 1024.0;`  
  `float tempC = (voltage - 0.5) * 100;`  
  `float tempF = (tempC * 9.0/5.0) + 32.0;`  
  `return tempF;`  
`}`  