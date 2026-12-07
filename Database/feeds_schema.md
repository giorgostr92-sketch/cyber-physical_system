# Δομή Βάσης Δεδομένων & Feeds (Adafruit IO)

Η αποθήκευση των χρονοσειρών (time-series) και των καταγραφών συμβάντων πραγματοποιείται στα εξής 10 Feeds του Adafruit IO:

## 1. Τηλεμετρία Αισθητήρων (Device -> Cloud)
Αποστέλλονται περιοδικά ανά **14 δευτερόλεπτα** (`sendInterval = 14000ms`):
* `temperature` *(Float)*: Θερμοκρασία σε °C.
* `humidity` *(Float)*: Σχετική υγρασία σε %.
* `acceleration` *(Float)*: Συνολικό μέτρο επιτάχυνσης ($\sqrt{a_x^2 + a_y^2 + a_z^2}$) σε $m/s^2$.

## 2. Καταγραφή Συμβάντων (Logs)
* `system-logs` *(String)*: Συγκεντρωτική συμβολοσειρά κατάστασης της μορφής:
  `Temp: 25.4C [NOR] | Hum: 55.0% [NOR] | Acc: 9.8 [NOR]`

## 3. Παραμετροποίηση Ορίων (Bidirectional Sync: Cloud <-> Device)
Επιτρέπουν την αλλαγή των ορίων τόσο από το Dashboard όσο και από το τοπικό μενού της LCD:
* `temp-warn-set` *(Float)*: Όριο προειδοποίησης θερμοκρασίας (Default: `30.0`).
* `temp-crit-set` *(Float)*: Κρίσιμο όριο θερμοκρασίας (Default: `40.0`).
* `acc-warn-set` *(Float)*: Όριο προειδοποίησης επιτάχυνσης (Default: `15.0`).
* `acc-crit-set` *(Float)*: Κρίσιμο όριο επιτάχυνσης (Default: `25.0`).
* `hum-warn-set` *(Float)*: Όριο προειδοποίησης υγρασίας (Default: `70.0`).
* `hum-crit-set` *(Float)*: Κρίσιμο όριο υγρασίας (Default: `85.0`).
