
Проект компилируется в ArduinoIDE для Arduino NANO.<br>
Прошивка выполняется командой: avrdude -B 125kHz -p m328p -c usbasp  -U flash:w:./file.hex:i -Uefuse:w:0xFD:m -Uhfuse:w:0xDA:m -Ulfuse:w:0xFF:m<br>
<br>
SS_SPI W5500 подключен к D6<br>
RESET W5500 подключен к A4<br>
RESET MAX3421 подключен к D10<br>
SS_SPI MAX3421 подключен к D7<br>
<br>
Atmega328P работает от 3.3v, с кварцем на 8MHz.<br>
