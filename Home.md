
Проект компилируется в ArduinoIDE для MiniCore.<br>
Board manager URL: https://mcudude.github.io/MiniCore/package_MCUdude_MiniCore_index.json<br>
Прошивка выполняется командой:<br>
avrdude -B 125kHz -p m328p -c usbasp  -U flash:w:./file.hex:i -Uefuse:w:0xFD:m -Uhfuse:w:0xDA:m -Ulfuse:w:0xFF:m<br>
<br>
SS_SPI W5500 подключен к D6<br>
RESET W5500 подключен к A4<br>
RESET MAX3421 подключен к D10<br>
SS_SPI MAX3421 подключен к D7<br>
<br>
Atmega328P работает от 3.3v, с кварцем на 8MHz.<br>
<br>
1. Сначала установить все пассивные элементы, кроме R13.<br>
2. Установить разъемы и ethernet трансформатор.<br>
3. Установить источники питания 7805 и 1117.<br>
4. Подать штатное питание.<br>
5. Проверить наличие напряжений 5v и 3.3v.<br>
6. Установить MAX3421, atmega328p, W5500.<br>
7. Подключить программатор usbasp с питанием 3.3v<br>
8. Для диагностики подключить ttl uart.<br>
9. Подключить программатор к USB компьютера, при отключенном штатном питании.<br>
10. Загрузить программу в atmega328p.<br>
11. После успешной загрузки установить перемычку R13.<br>
12. Убедиться в корректности работы используя ttl uart.<br>
<br>
