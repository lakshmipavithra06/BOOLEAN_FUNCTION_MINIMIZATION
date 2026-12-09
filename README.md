# BOOLEAN_FUNCTION_MINIMIZATION

**AIM:**

To implement the given logic function verify its operation in Quartus using Verilog programming.

F1= A’B’C’D’+AC’D’+B’CD’+A’BCD+BC’D 

F2=xy’z+x’y’z+w’xy+wx’y+wxy

**Equipment Required:**

Hardware – PCs, Cyclone II , USB flasher

**Software – Quartus prime**

**Theory**

**Logic Diagram**

**Procedure**

1.	Type the program in Quartus software.

2.	Compile and run the program.

3.	Generate the RTL schematic and save the logic diagram.

4.	Create nodes for inputs and outputs to generate the timing diagram.

5.	For different input combinations generate the timing diagram.


**Program:**

Program to implement the given logic function and to verify its operations in quartus using Verilog programming. 

```
module Exp2DE (
	input A,B,C,D,
	output F
);

assign F = (~A & ~B & ~C &~D) |
			  ( A & ~C & ~D)     |
			  (~B &  C & ~D)     |
			  (~A &  B &  C)     |
			  ( B & ~C &  D);
			  
endmodule
```

Developed by: Lakshmi pavithra M 

RegisterNumber: 212225220055


**Truth Table**


<img width="893" height="402" alt="image" src="https://github.com/user-attachments/assets/2ea12ac9-32d2-469d-a20a-a6320ce15452" />

**RTL realization**


<img width="1567" height="832" alt="image" src="https://github.com/user-attachments/assets/4362159f-e94e-47e9-9e02-2e35d2c6dc4d" />


**RTL**


<img width="1476" height="761" alt="image" src="https://github.com/user-attachments/assets/3c82711f-3f5c-47a1-96ab-62331d714560" />


**Result:**

Thus the given logic functions are implemented using and their operations are verified using Verilog programming.

