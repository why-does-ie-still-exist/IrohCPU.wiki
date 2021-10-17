# Sample Programs

### MOV testing


<table>
  <tr>
   <td>1100_0000_1010_1010
   </td>
   <td>mov ab, 10101010b
   </td>
  </tr>
  <tr>
   <td>1000_0000_0000_0001
   </td>
   <td>mov @0000001, ab
   </td>
  </tr>
</table>



### ADD testing


<table>
  <tr>
   <td>1100_0000_0000_1111
   </td>
   <td>mov ab, 00001111b
   </td>
  </tr>
  <tr>
   <td>1101_0000_0000_0001
   </td>
   <td>mov bb, 00000001b
   </td>
  </tr>
  <tr>
   <td>0000_1000_0000_0001
   </td>
   <td>add ab, bb
   </td>
  </tr>
</table>



### JMP testing


<table>
  <tr>
   <td>0
   </td>
   <td>1100_0000_1010_1010
   </td>
   <td>mov ab, 10101010b
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>0100_0001_0000_0010
   </td>
   <td>jmp @10b
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>0000_0000_0000_0001
   </td>
   <td>(Address we jump to)
   </td>
  </tr>
</table>



### JEZ Testing


<table>
  <tr>
   <td>0
   </td>
   <td>11 00 0000 10101010
   </td>
   <td>mov ab, 10101010b
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>11 00 1000 00000000
   </td>
   <td>Add ab, 0b
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>11 00 0010 11110000
   </td>
   <td>jez 240d
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>11 00 1001 10101010
   </td>
   <td>Sub ab, 10101010b
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>11 00 0010 00000110
   </td>
   <td>jez 6d
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>11 00 0001 00000101
   </td>
   <td>jmp 5d
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>11 00 0001 00000110
   </td>
   <td>jmp 6d
   </td>
  </tr>
</table>



### Multiplication Example


<table>
  <tr>
   <td>0
   </td>
   <td>11 00 0000 00000000
   </td>
   <td>mov ab, 0d
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>11 01 0000 00000101
   </td>
   <td>mov bb, 5d
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>11 10 0000 00000111
   </td>
   <td>mov cb, 7d
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>11 10 1000 00000000
   </td>
   <td>add cb, 0d
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>11 00 0010 00001000
   </td>
   <td>jez 8d
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>00 00 1000 00000001
   </td>
   <td>add ab, bb
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>11 10 1001 00000001
   </td>
   <td>sub cb, 1d
   </td>
  </tr>
  <tr>
   <td>7
   </td>
   <td>11 00 0001 00000011
   </td>
   <td>jmp 3d
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>11 00 0001 00001000
   </td>
   <td>jmp 8d
   </td>
  </tr>
</table>

