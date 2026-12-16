AX/BX/CX/DX - These are the common register used for multiple purpose. it stores 2 Byte (For AX AH{High byte}, AL{Low byte}). 

SI/DI/SP/BP - These are pointer register used to store addres of different memory locations. SI - Source Index, Uses for storing adress of char of string. SP - Stack Pointer, use to store starting location of stack.

IP - Instruction Pointer, Use to store location of next command to be execute. 

CS/DS/SS/ES - CS - Code Segment, Use to store location of segment where active code is. DS - Data segment; SS - Stack segment, for stack segment in use; ES - Extra segment. 

Segment:Offset
[(Segment * 16) + Offset]
(In base-16, Multiplying with 16 just append one 0 at the end)

0x07C0:0x0000 = 0x_____
0x7C00

0x0050:0x0100 = 0x_____
0x0600