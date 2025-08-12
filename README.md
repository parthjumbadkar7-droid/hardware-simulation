# hardware simulation

// ESP32 LED Blink Control with Switch
// LED blinks when switch is ON, turns OFF when switch is OFF

// Pin definitions
const int LED_PIN = 2;        
const int SWITCH_PIN = 4;     
unsigned long previousMillis = 0;
const long blinkInterval = 500;   
bool ledState = LOW;

void setup() {

  Serial.begin(115200);
  
  pinMode(LED_PIN, OUTPUT);
  pinMode(SWITCH_PIN, INPUT_PULLUP);  
  
  digitalWrite(LED_PIN, LOW);
  
  Serial.println("ESP32 LED Switch Control Ready");
  Serial.println("Switch ON = LED Blinks, Switch OFF = LED Off");
}

void loop() {

  bool switchState = !digitalRead(SWITCH_PIN);  
  
  if (switchState) {

    unsigned long currentMillis = millis();
    
    if (currentMillis - previousMillis >= blinkInterval) {
      previousMillis = currentMillis;
      
      ledState = !ledState;
      digitalWrite(LED_PIN, ledState);
    }
  } else {
    
    digitalWrite(LED_PIN, LOW);
    ledState = LOW;
    previousMillis = millis(); 
  }
  
  
  delay(10);
}
