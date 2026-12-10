# EXPERIMENT--01-ALP-FOR-8086

## Aim: 
To Write and execute ALP on fundamental arithmetic and logical operations

## Components required: 
8086  emulator 

## Theory 
Running The Emulator (emu8086) Intro 8086 Microprocessor Emulator, also known as EMU8086, is an emulator of the program 8086 microprocessor. It is developed with a built-in 8086 assembler. This application is able to run programs on both PC desktops and laptops. This tool is primarily designed to copy or emulate hardware. These include the memory of a program, CPU, RAM, input and output devices, and even the display screen. There are instructions to follow when using this emulator. It can be executed into one of the two ways: backward or forward. There are also examples of assembly source code included. With this, it allows the programming of assembly language, reverse engineering, hardware architecture, and creating miniature operating system (OS). The user interface of 8086 Microprocessor Emulator is simple and easy to manage. There are five major buttons with icons and titles included. These are “Load”, “Reload”, “Step Back”, “Single Step”, and “Run”. Above those buttons is the menu that includes “File”, “View”, “Virtual Devices”, “Virtual Drive”, and “Help”. Below the buttons is a series of choices that are usually in numbers and codes. At the leftmost part is an area called “Registers” with an indication of either “H” or “L”. The other side is divided into two, which enables users to manually reset, debug, flag, etc. What is 8086 emulator emu8086 is an emulator of Intel 8086 (AMD compatible) microprocessor with integrated 8086 assembler and tutorials for beginners. Emulator runs programs like the real microprocessor in step-by-step mode. it shows registers, memory, stack, variables and flags.


 ## Running the Emulator :
1.	Download and install emu8086 (www.emu8086.com) It is usually installed in C:\EMU8086 subfolder in the “Windows” directory
2.	Run  emu8086 icon (on the desktop or in the c:\EMU8086 folder of window) It has green color 
3.	Write the code for the appropriate program for ADDITION,SUBTRACTION, MULTIPLICATION,  DIVISION operations 
4.	Compile the program and check for the errors 
5.	Run (once there is no syntax error) 
6.	Click OK to see/view the output of your program on the Emulator screen. 

7.	After running the program, another menu screen will be displayed, where you have the option to “View” symbol table,

![image](https://user-images.githubusercontent.com/36288975/189273263-d65baae9-4b8f-4723-afb3-c0ffa4052b04.png)<br>
9.	Click on emulate to start emulation 

![image](https://user-images.githubusercontent.com/36288975/189273273-9bb36ec1-e2e8-4892-8d35-37707332bfdc.png)<br>
10.	If no errors are found click on run the program and check the status of various flags in the flags tab as shown below <br>

![image](https://user-images.githubusercontent.com/36288975/189273277-113a2a33-4a40-4ff8-95a5-ecd3a1f504fe.png)

## Programs for arithmetic operations :
### Addition
```
Org 100h
Mov ax, [1100h]
Mov bx, [1102h]
add ax,bx
Mov [1200h], ax
hlt
```

### Output  
<img width="1920" height="1080" alt="Screenshot 2026-12-02 142416" src="https://github.com/user-attachments/assets/9bf2a89e-9cc5-45f6-b68f-00d7894f0893" />

 
### Subtraction
```
Org 100h
Mov ax, [1100h]
Mov bx, [1102h]
sub ax,bx
Mov [1200h], ax
hlt
```

### Output  
<img width="1920" height="1080" alt="Screenshot 2026-12-02 142604" src="https://github.com/user-attachments/assets/2a81c3cf-b62e-4537-9a35-efbd40e0f0d0" />


### Multiplication
```
Org 100h
Mov ax, [1100h]
Mov bx, [1102h]
mul bx
Mov [1200h], ax
hlt
```
### Output  
<img width="1920" height="1080" alt="Screenshot 2026-12-02 142852" src="https://github.com/user-attachments/assets/86eeacd6-5e6b-4a6d-b290-ca1120236c56" />



### Division 
```
Org 100h
Mov ax, [1100h]
Mov bx, [1102h]
mul bx
Mov [1200h], ax
hlt
```

### Output  
<img width="1920" height="1080" alt="Screenshot 2026-12-02 142950" src="https://github.com/user-attachments/assets/5dc0420a-a881-484f-bc1d-023ddad73aac" />

## Programs for logical operations :

### AND
```
org 100h
MOV BX, 3527H
MOV CX, 2968H
AND BX, CX
hlt
```

### Output 
<img width="1920" height="1080" alt="Screenshot 2026-12-02 152321" src="https://github.com/user-attachments/assets/8bf25506-fd90-446d-a688-b5f00c6132e8" />

### NAND
```
org 100h
MOV BX, 3527H
MOV CX, 2968H
AND BX, CX
NOT BX
hlt
```

### Output 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2cd02537-8290-4bfe-9885-d94972368d1a" />

### OR
```
org 100h
MOV BX, 3527H
MOV CX, 2968H
OR BX, CX
hlt
```

### Output 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ef46699c-f6f8-4848-bf5d-4c3a802ecc2f" />

### NOR
```
org 100h
MOV BX, 3527H
MOV CX, 2968H
OR BX, CX
NOT BX
hlt
```

### Output 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/82573e49-c1a7-4495-9e90-9e8ce4a13f5f" />

### EX-OR
```
org 100h
MOV BX, 3527H
MOV CX, 2968H
XOR BX, CX
hlt
```

### Output 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5b9302ca-e5c2-4fd5-b952-d012a6730313" />

### EX-NOR
```
org 100h
MOV BX, 3527H
MOV CX, 2968H
XOR BX, CX
NOT BX
hlt
```

### Output 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a2d8a808-ea40-4df5-919b-c46a0cb08fdf" />


## Result :
Thus, the program has been executed successfully.
