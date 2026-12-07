# Διαμόρφωση Dashboard (Adafruit IO)

Το περιβάλλον εποπτείας (Dashboard) χωρίζεται σε 3 λειτουργικές ενότητες:

1. **Live Monitoring (Gauges & Line Charts):**
   * **Temperature Gauge & History Graph:** Συνδεδεμένο στο feed `temperature`.
   * **Humidity Gauge & History Graph:** Συνδεδεμένο στο feed `humidity`.
   * **Vibration/Acceleration Gauge & Graph:** Συνδεδεμένο στο feed `acceleration`.
2. **Remote Threshold Control (Sliders / Number Inputs):**
   * 6 πεδία ρύθμισης συνδεδεμένα στα feeds `*-warn-set` και `*-crit-set` για απομακρυσμένη τροποποίηση των ορίων συναγερμού.
3. **System Event Stream (Stream Block):**
   * Συνδεδεμένο στο feed `system-logs` για ζωντανή προβολή των καταστάσεων (`[NOR]`, `[WAR]`, `[CRT]`).
