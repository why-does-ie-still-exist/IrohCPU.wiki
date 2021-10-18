

# The Iroh CPU Instruction Reference


<table>
  <tr>
   <td>Bit Position
   </td>
   <td>Meaning
   </td>
  </tr>
  <tr>
   <td>0-7
   </td>
   <td>Immediate operand, mem address, or 0-1 indicates reg
   </td>
  </tr>
  <tr>
   <td>8-11
   </td>
   <td>instruction
   </td>
  </tr>
  <tr>
   <td>12-13
   </td>
   <td>Indicates other reg
   </td>
  </tr>
  <tr>
   <td>14-15
   </td>
   <td>Indicates imm or mem and direction of operands
   </td>
  </tr>
</table>



## Bit Position 14-15(Two operand instructions)


<table>
  <tr>
   <td>Bit pattern
   </td>
   <td>Meaning
   </td>
  </tr>
  <tr>
   <td>00
   </td>
   <td>Two regs, dest in 12-13, source in 0-1
   </td>
  </tr>
  <tr>
   <td>01
   </td>
   <td>Dest is reg in 12-13, source is mem
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>Dest is mem, source is reg in 12-13
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>Dest is reg in 12-13, source is imm
   </td>
  </tr>
</table>



## Bit Position 14-15(Single operand instructions)


<table>
  <tr>
   <td>Bit pattern
   </td>
   <td>Operand type
   </td>
  </tr>
  <tr>
   <td>00
   </td>
   <td>Reg in 12-13
   </td>
  </tr>
  <tr>
   <td>01
   </td>
   <td>mem
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>mem
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>imm
   </td>
  </tr>
</table>



## Registers and Bits


<table>
  <tr>
   <td>Bit pattern
   </td>
   <td>General Purpose Register
   </td>
  </tr>
  <tr>
   <td>00
   </td>
   <td>ab
   </td>
  </tr>
  <tr>
   <td>01
   </td>
   <td>bb
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>cb
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>db
   </td>
  </tr>
</table>



## Other Registers

There are also two other registers, PC(Program Counter) and SP(Stack POINTER) that are only modified by instructions.


## Instructions


### ADD (1000)

add (dest : reg) (source : reg/mem/imm)


### SUB (1001)

sub (dest : reg) (source : reg/mem/imm)


### MOV (0000)

**mov (dest : reg) (source : reg/mem/imm)**

dest: reg to write to

src: value to write

**mov (dest : mem) (source : reg/imm)**

dest: mem to write to

src: value to write

_Note: this only works with VALUES and values at fixed memory addresses, i.e. moving a reg to a mem will not dereference the reg & write the value in memory, it will just write the value of the reg. GET and WRITE dereference their src._


### JMP (0001)

jmp (dest : reg/mem/imm)


### JEZ (0010)

jez (dest : reg/mem/imm)


### GET (0011)

**get (dest: reg) (src: reg/mem)**

dest: reg to write to

src : address of memory to fetch from


### WRITE (0100)

**wrt (dest:reg/mem) (src: reg)**

dest: address of memory to write to

src: value to write
