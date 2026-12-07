# Hardware & Συνδεσμολογία (Pinout)

## Λίστα Υλικών (Bill of Materials)
* **Μικροελεγκτής:** ESP32 Development Board
* **Αισθητήρας Θερμοκρασίας/Υγρασίας:** DHT22 (AM2302)
* **Αισθητήρας Επιτάχυνσης/Δονήσεων:** MPU6050 (I2C)
* **Οθόνη:** LCD 20x4 με I2C Backpack (Διεύθυνση `0x27`)
* **Ενεργοποιητές (Actuators):** DC Motor / Relay module & Active Buzzer
* **Διεπαφή Χρήστη:** 4x Push Buttons (Active LOW με `INPUT_PULLUP`)

## Αντιστοίχιση Ακροδεκτών (ESP32 Pinout)

| Εξάρτημα | Λειτουργία | ESP32 GPIO Pin | Σημειώσεις |
| :--- | :--- | :---: | :--- |
| **I2C Bus (LCD & MPU6050)** | SDA | `GPIO 6` | Κοινός δίαυλος I2C |
| **I2C Bus (LCD & MPU6050)** | SCL | `GPIO 7` | Κοινός δίαυλος I2C |
| **DHT22** | Data | `GPIO 2` | Απαιτεί pull-up αντίσταση |
| **Motor / Actuator** | Output | `GPIO 4` | Active HIGH (Ασφάλεια/Ψύξη) |
| **Buzzer** | Output | `GPIO 9` | Active HIGH (Latched Alarm) |
| **Button 1 (SCROLL)** | Input | `GPIO 13` | Πλοήγηση μενού / Αύξηση τιμής (+1) |
| **Button 2 (ENTER)** | Input | `GPIO 19` | Επιλογή / Αποθήκευση |
| **Button 3 (STOP)** | Input | `GPIO 23` | Emergency Stop Toggle |
| **Button 4 (RESET)** | Input | `GPIO 21` | Σίγαση Buzzer (Unlatch) |
