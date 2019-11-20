## 5.1 Pushbutton (Digital Input)
i. Hverju myndi það breyta ef við myndum tengja viðnám í 5V í staðinn fyrir jörð (GND)?

**Svar:** :Þá er enginn jörð tengd við peruna og þá er ekki hægt að kveikja á henni

ii. Afhverju þarf pinni 2 að vera tengdur við jörð?

**Svar:** pinni 2 er tengdur í jörð af því að hann er ingangur

iii.	Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt.

**Svar:** [iii Code lýsa stöðugt](https://github.com/ottarorri/verk/blob/master/verk%205/pushbutton_digital_input_1.ino)

## 5.2 Potentiometer (Analog Input)
i.	Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?

**Svar:**

ii.	Hvað gerist ef við tengjum digital skynjara við analog pinna?

**Svar:**


## 5.3 Using the Serial Monitor

i. Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?

**Svar:**

## 5.4 Photorestistor (Analog Input)

i. Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?
analogWrite(9, map(sensorValue, 0, 1023, 0, 255));
