# GATHERING PERTINENT INFORMATION
## Pertinent Information about Smart Baby Monitoring Cradle

A Smart Baby Monitoring Cradle is designed to improve infant safety and comfort by continuously observing important environmental conditions around the baby. Infants require constant attention because they cannot clearly communicate their needs except through crying or behavioral changes. In many situations caregivers may not always be able to monitor the baby continuously, especially during nighttime or while performing daily activities.
By integrating sensors and electronic systems into the cradle, it becomes possible to automatically detect conditions that may cause discomfort or risk to the baby. These systems use different sensors and a microcontroller to collect information and trigger alerts when abnormal conditions are detected. The main monitoring parameters used in such systems include cry detection, temperature monitoring, mattress wetness detection, and a microcontroller-based control system.
### Cry Detection
Crying is the primary way infants communicate discomfort, hunger, or distress. Babies cry when they need attention from caregivers or when they experience discomfort due to hunger, temperature changes, or wet bedding. Detecting crying quickly allows caregivers to respond promptly and take necessary actions.
In smart baby monitoring systems, cry detection is typically implemented using a sound sensor or microphone. The sensor continuously monitors the sound levels near the cradle and detects when the sound intensity exceeds a certain threshold. Once crying is detected, the sensor sends a signal to the microcontroller which then activates an alert system such as a buzzer or indicator.
This feature ensures that caregivers can quickly recognize when the baby requires attention.

Source:
https://en.wikipedia.org/wiki/Sound_sensor⁠

### Temperature Monitoring
Temperature is an important environmental factor affecting the comfort and health of infants. Babies are sensitive to temperature variations and may become uncomfortable if the surroundings are too hot or too cold. Maintaining an appropriate temperature is essential for ensuring safe and comfortable sleep.
Temperature sensors can be used to measure the ambient temperature around the cradle. These sensors continuously collect temperature data and send it to the microcontroller for processing. If the temperature falls outside the recommended safe range, the system can activate an alert to notify caregivers so they can adjust the room temperature accordingly.

Source:
https://en.wikipedia.org/wiki/Temperature_sensor⁠

### Mattress Wetness Detection
Maintaining clean and dry bedding is another important factor in infant care. Wet bedding may occur due to diaper leakage or accidental spills and may cause discomfort, irritation, or hygiene problems if not addressed promptly.
Moisture sensors can be used to detect the presence of liquid in the mattress area. These sensors work by detecting changes in electrical conductivity caused by moisture. When wetness is detected, the sensor sends a signal to the microcontroller which then activates an alert system.
This allows caregivers to quickly replace the bedding and restore comfort for the baby.

Source:
https://en.wikipedia.org/wiki/Moisture_sensor⁠

### Microcontroller-Based Monitoring System
A microcontroller acts as the central control unit of the smart baby monitoring cradle. It collects input data from various sensors such as sound sensors, temperature sensors, and moisture sensors. The microcontroller processes this data and determines whether the readings fall within safe limits.
If abnormal conditions are detected, the microcontroller can activate output devices such as buzzers or indicator lights to notify caregivers. Microcontrollers such as Arduino are commonly used in monitoring systems because they are compact, reliable, and capable of handling multiple sensor inputs simultaneously.
Using a microcontroller allows the cradle to function as an automated monitoring system that continuously checks the baby’s environment.

Source:
https://en.wikipedia.org/wiki/Microcontroller⁠

### Safety Considerations in Smart Cradle Design
Safety is the most important consideration when designing a system for infants. All electronic components must be securely enclosed and properly insulated so that the baby cannot come into contact with wires or circuits. Sensors must also be placed carefully so that they do not interfere with the baby’s comfort or sleeping position.
The cradle should remain stable and structurally safe while accommodating the electronic monitoring components. The system should also operate with low power consumption and minimal heat generation to ensure safe and reliable operation.
These safety considerations ensure that the smart cradle improves monitoring without compromising infant safety.

Source:
https://en.wikipedia.org/wiki/Infant⁠

# Basic Components of Smart Cradle
|SI.No|Components|Description|Picture|
|-----|----------|-----------|-------|
|1|Servo Motor|A servo motor is a high-precision, closed-loop actuator that converts electrical signals into precise angular or linear position, speed, and torque.|![Servo Motor](https://www.google.com/imgres?q=what%20does%20servo%20motor%20do&imgurl=http%3A%2F%2Fwww.scienceprojectkitchennai.com%2Fimages%2FServo-Motor.jpg&imgrefurl=http%3A%2F%2Fwww.scienceprojectkitchennai.com%2Farduino-servo-motor-montrol-using-arduino-in-chennai.php&docid=W_1m2pM-yfhm4M&tbnid=x_EbRs8SJ9s1fM&vet=12ahUKEwjS88rKoKKTAxXPZWwGHVkCEXkQnPAOegQIKxAB..i&w=625&h=400&hcb=2&ved=2ahUKEwjS88rKoKKTAxXPZWwGHVkCEXkQnPAOegQIKxAB)|
|2|Mic+Arduino|An Arduino combined with a microphone module converts sound waves into electrical signals, allowing the Arduino to measure sound intensity, detect noises, or trigger actions based on volume levels.|![Arduino+Mic](https://www.google.com/imgres?q=what%20does%20Arduino%2BMic%20do&imgurl=https%3A%2F%2Fwww.circuitbasics.com%2Fwp-content%2Fuploads%2F2020%2F06%2FKeyes-KY-038-Microphone-Module-1024x534.jpg&imgrefurl=https%3A%2F%2Fwww.circuitbasics.com%2Fhow-to-use-microphones-on-the-arduino%2F&docid=xLTJ_o3WsQAwnM&tbnid=TJPbvl0QjSxGEM&vet=12ahUKEwjoo6v2oaKTAxUdV2wGHeYRK2cQnPAOegQIFxAB..i&w=1024&h=534&hcb=2&ved=2ahUKEwjoo6v2oaKTAxUdV2wGHeYRK2cQnPAOegQIFxAB)|
|3|DHT11 Sensor|The DS18B20 is a digital thermometer used for precise temperature measurement|![DHT11 Sensor](https://components101.com/sensors/ds18b20-temperature-sensor)|
|4|Moisture Sensor|A moisture sensor in a baby monitoring cradle detects or bedwetting in real-time by monitoring moisture levels in the mattress.|![Moisture Sensor](https://www.google.com/imgres?q=moisture%20sesor%20for%20cradle&imgurl=https%3A%2F%2Fstatic.wixstatic.com%2Fmedia%2Fa5ba95_3817066cf30c4b7696dd62927708b9f1~mv2.jpg%2Fv1%2Ffill%2Fw_560%2Ch_560%2Cal_c%2Clg_1%2Cq_80%2Cenc_avif%2Cquality_auto%2Fa5ba95_3817066cf30c4b7696dd62927708b9f1~mv2.jpg&imgrefurl=https%3A%2F%2Fwww.myinnovation.in%2Fproduct-page%2Fsoil-moister-sensor%3Fsrsltid%3DAfmBOoqTxefuXTXd2VHH83H7-9KJfkGZqSPvCr6Z84OdiaPsssXPTFeu&docid=tz59pyHd-sIQhM&tbnid=NVf2SNCsUOdCVM&vet=12ahUKEwi2jY2ipKKTAxUPUGwGHUiWHGsQnPAOegQIGhAB..i&w=560&h=560&hcb=2&ved=2ahUKEwi2jY2ipKKTAxUPUGwGHUiWHGsQnPAOegQIGhAB)|
|5|Mini Buzzer and App alert|In a smart baby cradle, the mini buzzer serves as an audible alarm that activates immediately when the cradle’s wet sensor (often a moisture or raindrop sensor) detects liquid, such as urine, and app will get notification if it is wet|![Mini Buzzer](https://www.google.com/imgres?q=mini%20buzzer&imgurl=http%3A%2F%2Fwww.tomsonelectronics.com%2Fcdn%2Fshop%2Fproducts%2Fbuzzer.png%3Fv%3D1556534598&imgrefurl=https%3A%2F%2Fwww.tomsonelectronics.com%2Fproducts%2Fmini-buzzer-5v-black%3Fsrsltid%3DAfmBOor4ky0mtKwecafZUKJYBXmF8_doshzP2ZA5AwcBAynZyqmTlawy&docid=NOECj850CpDziM&tbnid=WHv3dZ56MCwAWM&vet=12ahUKEwjJvPGKpqKTAxUSoGMGHd5eO5YQnPAOegQIGhAB..i&w=1024&h=1024&hcb=2&ved=2ahUKEwjJvPGKpqKTAxUSoGMGHd5eO5YQnPAOegQIGhAB)![App Alert](https://www.google.com/imgres?q=App%20alert&imgurl=https%3A%2F%2Fliving.geico.com%2Fwp-content%2Fuploads%2Femergency-app-alert-post.jpg&imgrefurl=https%3A%2F%2Fliving.geico.com%2Fhome%2Ftechnology%2F10-apps-twitter-feeds-to-use-in-an-emergency%2F&docid=GxlYuvpidQjNyM&tbnid=J44ur-ayaF6GzM&vet=12ahUKEwjYrq-ppqKTAxXa1jgGHXYgBIsQnPAOegQIExAB..i&w=600&h=400&hcb=2&ved=2ahUKEwjYrq-ppqKTAxXa1jgGHXYgBIsQnPAOegQIExAB)|
|6|AC Adapter|In a smart baby cradle, an AC adapter serves as the external power supply that converts high-voltage alternating current (AC) from a wall outlet into the low-voltage direct current (DC) required to safely run the cradle's electronic components.|![AC Adapter](https://www.google.com/imgres?q=AC%20adapter&imgurl=https%3A%2F%2Frukminim2.flixcart.com%2Fimage%2F480%2F640%2Fxif0q%2Fpsu%2F0%2Fk%2Fp%2F12-volt-3-amp-dc-adaptor-smps-power-supply-ac-to-dc-converter-original-imagzwtfazws9hwt.jpeg%3Fq%3D90&imgrefurl=https%3A%2F%2Fwww.flipkart.com%2Fdivinext-12-volt-5-amp-60-watt-power-supply-unit-ac-dc-smps-adaptor-charger-12v-5a-w-adapter%2Fp%2Fitmb13412457159c&docid=HJ386RIIlGVnGM&tbnid=98T0Xx0wjjqRkM&vet=12ahUKEwiT_oCUqKKTAxWIQ_UHHYq3PagQnPAOegQIIxAB..i&w=480&h=609&hcb=2&ved=2ahUKEwiT_oCUqKKTAxWIQ_UHHYq3PagQnPAOegQIIxAB)
|7|IR Sensor|Passive Infrared (PIR) sensors are commonly used to detect when a baby wakes up or moves significantly. They are highly effective for triggering automated responses like starting a motor to rock the cradle|![IR Sensor](https://www.google.com/imgres?q=IR%20sensor&imgurl=https%3A%2F%2Fm.media-amazon.com%2Fimages%2FI%2F51PWiZcYOqL._AC_UF1000%2C1000_QL80_.jpg&imgrefurl=https%3A%2F%2Fwww.amazon.in%2FREES52-Infrared-Obstacle-Avoidance-Arduino%2Fdp%2FB0731XLRBL&docid=tan2jdpMW-TDjM&tbnid=NsSaFsdSp-vNaM&vet=12ahUKEwjh8Ki5qaKTAxWcmK8BHQR1LSoQnPAOegQIEhAB..i&w=1000&h=1000&hcb=2&ved=2ahUKEwjh8Ki5qaKTAxWcmK8BHQR1LSoQnPAOegQIEhAB)|
rl)
