#  Config register on ADC
0000000  
7->0  

bit7  
RDY bit  
In  One-Shot  Conversion  mode,  writing  this  bit  to  “1”  initiates  a  newconversion.  
When reading, make sure this is a 1!  
If writing in one-shot mode, make sure to send a 1!  
  
bit6-5  
C1-C0: Channel selection bits  
00 = channel 1  
01 = channel 2  
  
bit4  
Conversion mode bit  
1 = continuous mode (default)  
0 = one shot: single converson, then goes into standby untill new write or read command  
  
bit3-4  
Sample rate selection bit  
00 = 240 SPS (12 bits) (default)  
01 = 60 SPS (14 bits)  
10 = 15 SPS (16 bits)  
  
bit 1-0  
PGA gain seleciton bits  
00 = x1 (default)  
01 = x2  
10 = x4  
11 = x8  

Sample config to write  
Channel 1, continous, 16 bits, x1 gain  
10011000  

WHEN READING:  
R/W, O/C, RDY need to be 110. RDY goes high after a conversion has been read.  