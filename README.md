# LED BLINKING USING ARDUINO AND FLASHING-OF-LEDS-WITH-LPC-1768

# AIM: 
   To interface and toggle the led with ARM LPC 1768 microprocessor and Led blinking using Arduino          
           
# COMPONENTS REQUIRED:
##  HARDWARE:
ARM LPC1768
ARDUINO BOARD
LED
## SOFTWARE:
KEIL MICRO VISION 4.0 IDE
EMBEDDED C

# PROCEDURE:


⮚	Open the Keil software and select the New uvision project from Project Menu as shown below.
⮚	Browse to your project folder and provide the project name and click on save.
⮚	Once the project is saved a new pop up “Select Device for Target” opens, Select the controller (NXP: LPC1768) from NXP (founded by philips) and click on OK.
⮚	Select the controller (NXP: LPC1768) and click on OK.
⮚	As LPC1768 needs the startup code, click on Yes option to include the LPC17xx Startup file.
⮚	Create a new file by file → new to write the program.
⮚	Type the code.
⮚	After typing the code save the file as main.c eg. (abc.c).
⮚	Right click target and Add the suitable files to source group1 and header for the project.
⮚	Add the main.c along with system_LPC17xx.c.
⮚	Build the project and fix the compiler errors/warnings if any.
⮚	Code is compiled with no errors. The .bin file is still not generated.
⮚	Right Click on Target Options to select the option for generating .bin file.
⮚	Set IROM1 start address as 0x2000. Bootloader will be stored from 0x0000- 0x2000 so application should start from 0x2000
⮚	Write	the	command	to	generate	the .bin file	from
.axf file
Command: fromelf --bin projectname.axf --output filename.bin
⮚	in c/c++ → include paths → desktop (00-libfiles).
⮚	.Bin file is generated after a rebuild.
⮚	Check the project folder for the generated .Bin file.

# ADD FILES:
Target1:
Source group1:
Startuplpc17xx.s, main.c (t), delay.c (t), systemlpc17xx.c (t), gpio.c (t)
Header:
Delay.h, stdutils.h, gpioi.h

# PIN DIAGRAM :
 <img width="485" height="483" alt="image" src="https://github.com/user-attachments/assets/7c3478f3-08fc-4045-a13f-d85e868a78e1" />


# CIRCUIT DIAGRAM:
 <img width="517" height="247" alt="image" src="https://github.com/user-attachments/assets/650b83f5-f072-4d0f-9296-4ef9ce6f0077" />

 
# PROGRAM:
### ARDUINO PROGRAM

### KEIL 

#include <lpc17xx.h> 
#include "pwm.h" 
#include "delay.h" 
#define CYCLE_TIME 255
int main() 
{
    int dutyCycle;
    SystemInit();             
    PWM_Init(CYCLE_TIME);    
    PWM_Start(PWM_2|PWM_3|PWM_4|PWM_5); 
    while(1)
    {

        for(dutyCycle=0;dutyCycle<CYCLE_TIME;dutyCycle++) /* Increase the Brightness of the Leds */
        {
            PWM_SetDutyCycle(PWM_2,dutyCycle);  //P2_1
            PWM_SetDutyCycle(PWM_3,dutyCycle);  //P2_2
            PWM_SetDutyCycle(PWM_4,dutyCycle);  //P2_3
            PWM_SetDutyCycle(PWM_5,dutyCycle);  //P2_4
            DELAY_ms(500);
        }

        for(dutyCycle=CYCLE_TIME;dutyCycle>0;dutyCycle--) /* Decrease the Brightness of the Leds */
        {
            PWM_SetDutyCycle(PWM_1,dutyCycle);  //P2_0
            PWM_SetDutyCycle(PWM_2,dutyCycle);  //P2_1
            PWM_SetDutyCycle(PWM_3,dutyCycle);  //P2_2
            PWM_SetDutyCycle(PWM_4,dutyCycle);  //P2_3
            DELAY_ms(500);
        }
    }    
 
# Output:
<img width="413" height="301" alt="image" src="https://github.com/user-attachments/assets/2bcfb704-6f14-4015-b0fe-895de394ee65" />



RESULT:
Thus a LED is interfaced with ARM LPC1768 microprocessor and its blinking was verified successfully.
