# Microchip_APP-MASTERS25-1_VSCode
## Writing Date : 2026Q1
Exercise VSCode and APP-MASTERS25-1
<br>![pic](pico/pic0/1.jpg)<br>
<br>

## Important
<br>![pic](pico/pic0/00.png)<br>
Button of explorer<br>
hot key is ctrl+shift+e <br>

<br>![pic](pico/pic0/000.png)<br>
This is [Command Palette]<br>
Press ctrl+shift+p ,  show command palette with MPLAB task , usually use this. <br>
Press ctrl+p , show command palette only, press ">" to show MPLAB task. <br>
<br>
<br>
<br>
### correct button
<br>![pic](pico/pic00/c1.png)<br>
<br>![pic](pico/pic00/c2.png)<br>


## Exercise 0 : Install VSCode with Microchip extension in ubuntu 22
[ex0](ex00.md)<br>
[ex0b](ex00b.md)<br>
<br>![pic](pico/pic00/f.png)<br>

## Exercise 1 : Using VSCode to flash factory fw which is created by MPLAB X IDE
<br>
open/import code which created by MPLAB X IDE.

[ex1](ex1.md)<br>


## Exercise 2 : flash blank project by VScode
[ex2](ex2.md)<br>

## Exercise 3 : LED1 test, MCC (microchip code configurator)
Just turn on LED1.<br>
<br>![pic](pico/pic3/51s.jpg)<br>
[Create a project](ex3a.md)<br>
[Run MCC and coding](ex3b.md)<br>
[Build and program to device](ex3c.md)<br>


## Exercise 4 : Blink LED1 by AI coding
evk_setting_lcd02.zip 是一個linux_vscode的專案, 已經設定好了LEDx4, ADC, UART, I2C for OLED.<br>
解開後更名為test01,
再用linux_vscode開啟資料夾test01,就可以快速完成MCC的設定步驟<br>
實驗AI coding/prompt的功能<br>
[ex4](ex4.md)<br>


## Exercise 5 : Blinking LED with timer callback
Please refer to the Masters_2025 teaching course / MCU / Lab1.<br>
Reading the PDF to get more information.<br>
The teaching course is for MPLAB X IDE.<br>
It is ok for VSCode, too.<br>
[ex5](ex5.md)<br>

## Exercise 6 : ADC with timer callback, Data Visualizer
Please refer to the Masters_2025 teaching course / MCU / Lab2.<br>
Reading the PDF to get more information.<br>
The teaching course is for MPLAB X IDE.<br>
It is ok for win10 VSCode, too.<br>
ubuntu 22  VSCode, need below command for ttyACM0: <br> 
sudo usermod -aG dialout \<username\> <br>
![pic](pico/pic6/s16.png)<br>
[ex6](ex6.md)<br>

## Exercise 7 : ADC, Data Visualizer, Time Plot, by AI coding
![pic](pico/pic7/s5.png)<br>
[ex7](ex7.md)<br>

## Exercise 8 : OLED SSD1306
Please refer to the Masters_2025 teaching course / MCU / Lab3.<br>
Reading the PDF to get more information.<br>
The teaching course is for MPLAB X IDE.<br>
It is ok for ubuntu 22 VSCode, too.<br>
![pic](pico/pic8/s_sample.jpg)<br>
[ex8](ex8.md)<br>

## Exercise 9 : Stream LED by AI Coding
[ex9](ex9.md)<br>

## Exercise 11 : OLED draw
![pic](pico/pic11_oled_draw/1.jpg)<br>
extract evk_setting_lcd02.zip and rename test01/ <br>
copy file in ex11_oled_draw to test01/ <br>
VSCode open test01/ , build and flash it. <br>
