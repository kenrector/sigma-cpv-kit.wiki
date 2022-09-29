[Assembly Program](http://bitsavers.org/pdf/sds/sigma/lang/) (AP) is a powerful meta-assembler. Much of CP-V system software is written in AP or it's predecessor Meta-Symbol.

Below is a sample program that reads one line from the user console and prints it out. The program makes of CP-V system services mostly defined documented in the [Batch Processing Reference Manual](http://bitsavers.org/pdf/sds/sigma/cp-v/901764H_Batch_Processing_Reference_Man_Sep78.pdf). Additional system services are documented, such as M:PC, in other reference manuals. M:PC sets the prompt character, which is documented in the [Time-Sharing Reference Manual](http://bitsavers.org/pdf/sds/sigma/cp-v/900907H_CP-V_timesharingRef_Sep78.pdf)

### Create Source File

Use the [TEL](http://bitsavers.org/pdf/sds/sigma/cp-v/901692D-4_Time-Sharing_Users_Guide_Dec75.pdf) BUILD command to create a file in the [EDIT](http://bitsavers.org/pdf/sds/sigma/cp-v/900907H_CP-V_timesharingRef_Sep78.pdf) processor. EDIT is a line at a time editor, but can be quite powerful.

```
!B SI:READ
TELE-EDIT HERE
*IN
   1.000         SYSTEM    SIG7
   2.000         SYSTEM    BPM
   3.000 *
   4.000         REF       M:SI
   5.000         REF       M:UC
   6.000 *
   7.000         DEF       START,B#BUF,READ_SZ
   8.000         CSECT     1
   9.000 *
  10.000 START   M:PC      '>'
  11.000         M:READ    M:SI,(BUF,B#BUF),(SIZE,79)
  12.000         LI,1      0
  13.000 LOOP0   LB,3      B#BUF,1
  14.000         AI,1      1
  15.000         CI,3      X'0D'
  16.000         BNE       LOOP0
  17.000         AI,1      -1
  18.000         STW,1     READ_SZ
  19.000         M:WRITE   M:UC,(BUF,B#BUF),(SIZE,*READ_SZ)
  20.000         M:EXIT
  21.000 *
  22.000         CSECT     0
  23.000 B#BUF   RES       20
  24.000 READ_SZ RES       1
  25.000         END       START
  26.000
*END
```

### Assemble Source

The AP command processor reads the source deck and produces a binary Relocatable Object Module (ROM):

```
!AP SI:READ OVER BO:READ
 TELEFILE ASSEMBLY PROGRAM
 OPTIONS >
 * NO UNDEFINED SYMBOLS
 *    ERROR SEVERITY LEVEL: 0
 * NO ERROR LINES
```

### Link ROM

The LYNX command processor reads ROM files and produces and executable Load Module (LM):

```
!LYNX BO:READ OVER READ
   * * ALLOCATION SUMMARY * *
PROTECTION      LOCATION  HEX PAGES   DEC PAGES

DATA (00)         A000           1           1
PROCEDURE (01)    A400           1           1
DCB (10)          A200           1           1
```

### Execute User Program

```
!READ
>HI THERE!
HI THERE!
```
