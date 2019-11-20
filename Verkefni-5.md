## 5.1 Pushbutton (Digital Input)
**i.** Hverju myndi það breyta ef við myndum tengja viðnám í 5V í staðinn fyrir jörð (GND)?

**Svar:** :Því að þá er enginn jörð tengd við peruna og vegna þess er ekki hægt að kveikja á henni.

**ii.** Afhverju þarf pinni 2 að vera tengdur við jörð?

**Svar:** pinni 2 er tengdur í jörð útaf því hann er ingangur.

**iii.**	Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt.

**Svar:** Breytir Buttonstate frá HIGH yfir í LOW. [iii Code fyrir LED að lýsa stöðugt](https://github.com/ottarorri/verk/blob/master/verk%205/pushbutton_digital_input_1.ino)

## 5.2 Potentiometer (Analog Input)
**i.**	Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?

**Svar:** Analog to Digital Converter (ADC) er mjög gagnlegur hlutur sem breytir analog spennu á pinna í stafrænt númer. ADC geta verið mjög mismunandi milli örstýringar. ADC á Arduino er 10 bita ADC sem þýðir að það getur greint 1.024 (2 ^ 10) stök analog stig.

**ii.**	Hvað gerist ef við tengjum digital skynjara við analog pinna?

**Svar:** maður mun líklegast sjá ADC gildi mjög nálægt 1023 (eða 5V sem er binary 1) eða mjög nálægt 0 (eða 0V sem er binary 0).


## 5.3 Using the Serial Monitor

**i.** Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?

**Svar:** serial.begin (9600) er skipun sem þú gefur Arduino til að hefja raðsamskipti. 9600 bitar á sekúndu er venjulegt fyrir Arduino og er fullkomlega nóg fyrir flesta notendur, en þú gætir breytt því í aðra hraða til dæmis ef þú breytir Serial.begin í (57600) þá myndiru stilla Arduino til að senda á 57600 bita á sekúndu. Þú þarft að stilla hvaða hugbúnað sem þú notar á tölvuna þína (eins og raðskjárinn á Arduino IDE) á sama hraða til að sjá gögnin sem send eru.

## 5.4 Photorestistor (Analog Input)

**i.** Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?
analogWrite(9, map(sensorValue, 0, 1023, 0, 255));

**Svar:** Það skrifar hliðstætt gildi (PWM-bylgju) í pinna. Það getur verið notað til að kveikja á LED á mismunandi birtustigi eða keyra mótor á ýmsum hraða. Eftir call  analogWrite () mun pinninn mynda stöðuga rétthyrnda bylgju af tilteknu skylduferli þar til næsta call í analogWrite () (eða call til digitalRead () eða digitalWrite ()) á sama pinna. Það þarf að vera á bilinu 0-255 því að 0 þýðir að það er alltaf slökkt á og 255 þýðir að það sé alltaf á eða kveikt.   
