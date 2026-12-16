# EXPERIMENT--01-ALP-FOR-8086
# Name : KALPANAA BABU TM
# Roll no : 212224230112
# Date of experiment : 11/12/2026





## Aim: To Write and execute ALP on fundamental arithmetic and logical operations
## Components required: 8086  emulator 
## Theory 
Running The Emulator (emu8086) Intro 8086 Microprocessor Emulator, also known as EMU8086, is an emulator of the program 8086 microprocessor. It is developed with a built-in 8086 assembler. This application is able to run programs on both PC desktops and laptops. This tool is primarily designed to copy or emulate hardware. These include the memory of a program, CPU, RAM, input and output devices, and even the display screen. There are instructions to follow when using this emulator. It can be executed into one of the two ways: backward or forward. There are also examples of assembly source code included. With this, it allows the programming of assembly language, reverse engineering, hardware architecture, and creating miniature operating system (OS). The user interface of 8086 Microprocessor Emulator is simple and easy to manage. There are five major buttons with icons and titles included. These are “Load”, “Reload”, “Step Back”, “Single Step”, and “Run”. Above those buttons is the menu that includes “File”, “View”, “Virtual Devices”, “Virtual Drive”, and “Help”. Below the buttons is a series of choices that are usually in numbers and codes. At the leftmost part is an area called “Registers” with an indication of either “H” or “L”. The other side is divided into two, which enables users to manually reset, debug, flag, etc. What is 8086 emulator emu8086 is an emulator of Intel 8086 (AMD compatible) microprocessor with integrated 8086 assembler and tutorials for beginners. Emulator runs programs like the real microprocessor in step-by-step mode. it shows registers, memory, stack, variables and flags.


 ## Running the Emulator :
1.	Download and install emu8086 (www.emu8086.com) It is usually installed in C:\EMU8086 subfolder in the “Windows” directory
2.	  Run  emu8086 icon (on the desktop or in the c:\EMU8086 folder of window) It has green color 
 
 
3.		write the code for the appropriate program for ADDITION,SUBTRACTION, MULTIPLICATION,  DIVISION operations 

4.	 Compile the program and check for the errors 
5.	Run (once there is no syntax error) 

6.	Click OK to see/view the output of your program on the Emulator screen. 


7.	After running the program, another menu screen will be displayed, where you have the option to “View” symbol table,
8.	 


![image](https://user-images.githubusercontent.com/36288975/189273263-d65baae9-4b8f-4723-afb3-c0ffa4052b04.png)











9.	Click on emulate to start emulation 








![image](https://user-images.githubusercontent.com/36288975/189273273-9bb36ec1-e2e8-4892-8d35-37707332bfdc.png)








10.	If no errors are found click on run the program and check the status of various flags in the flags tab as shown below 






![image](https://user-images.githubusercontent.com/36288975/189273277-113a2a33-4a40-4ff8-95a5-ecd3a1f504fe.png)







## Programs for arithmetic  operations

## Addition  of 16 bit ALP 

```asm
ORG 100H
MOV AX, [1000H]
MOV BX, [1002H]
ADD AX, BX
MOV [1004H], AX
HLT
```



## Output  
<img width="1916" height="1046" alt="image" src="https://github.com/user-attachments/assets/4ad265ed-a8d4-47a9-a0db-f7703884c2e3" />



 
## Subtraction   of 16 bit numbers  ALP 

```asm
ORG 100H
MOV AX, [1000H]
MOV BX, [1002H]
SUB AX, BX
MOV [1004H], AX
HLT
```
 
## Output  

<img width="1917" height="1042" alt="image" src="https://github.com/user-attachments/assets/e40fd163-0c66-451d-907e-aebe20901f7a" />

## Multiplication alp 

```asm
ORG 100H
MOV AX, [1000H]
MOV BX, [1002H]
MUL BX
MOV [1004H], AX
MOV [1006H], DX
HLT
```
 ## Output  
 
<img width="1917" height="1091" alt="image" src="https://github.com/user-attachments/assets/5f1a1958-025a-477a-b7be-e40dcb809695" />

<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/d57b5aaf-9e47-498d-b991-5226c80bc05b" />


## Division alp 

```asm
ORG 100H
MOV AX, [1000H]
MOV BX, [1002H]
XOR DX, DX
DIV BX
MOV [1004H], AX
MOV [1006H], DX
HLT
```

## Output  

<img width="1917" height="1083" alt="image" src="https://github.com/user-attachments/assets/bfd7ba8b-52f5-4988-9c21-faa84b3755a6" />



## AND Operation of 16 bit numbers ALP

```asm
ORG 100H
MOV BX, 0005H
MOV CX, 0003H
AND BX, CX
HLT
```
## Output
<img width="1917" height="1080" alt="image" src="https://github.com/user-attachments/assets/1a79b376-d367-4073-9790-d99be0c077f3" />

## NAND Operation of 16 bit numbers ALP
```
ORG 100H
MOV BX, 0005H
MOV CX, 0003H
AND BX, CX
NOT BX
HLT
```
## Output
<img width="1917" height="1072" alt="image" src="https://github.com/user-attachments/assets/d19fd7a6-c47d-4bff-91f3-0f7a60cc7628" />

## OR Operation of 16 bit numbers ALP

```asm
ORG 100H
MOV BX, 0005H
MOV CX, 0003H
OR BX, CX
HLT
```
## Output

<img width="1917" height="1067" alt="image" src="https://github.com/user-attachments/assets/ac220774-89e4-4be7-b012-3139571c5c2f" />


## NOR Operation of 16 bit numbers ALP
```
ORG 100H
MOV BX, 0005H
MOV CX, 0003H
OR BX, CX
NOT BX
HLT
```
## Output
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/78a275e2-3c89-4d79-8d58-dc66f3674b00" />

## XOR Operation of 16 bit numbers ALP

```asm
ORG 100H
MOV BX, 0005H
MOV CX, 0003H
XOR BX, CX
HLT
```

## Output

<img width="1917" height="1067" alt="image" src="https://github.com/user-attachments/assets/581c16bb-324f-4bbc-88ac-d2caff9dc6a2" />


## EX-NOR Operation of 16 bit numbers ALP

```asm
ORG 100H
MOV BX, 0005H
MOV CX, 0003H
XOR BX, CX
NOT BX
HLT
```

## Output
<img width="1917" height="1066" alt="image" src="https://github.com/user-attachments/assets/85d4de98-5c79-40b8-be9f-77a44edfb3c9" />


## Validation

<img width="1127" height="1600" alt="image" src="https://github.com/user-attachments/assets/e0617867-34ee-4ef8-9e4f-85c5478bafb2" />


<img width="1144" height="1600" alt="image" src="https://github.com/user-attachments/assets/77a4701d-8be3-418a-9049-65bb42f84c3c" />




## Result :
 
The execution of ALP on fundamental arithmetic and logical operations is completed successfully.







