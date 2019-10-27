# task02
```
/*
Decode the task02.dat file and find out the birth dates of John Doe and Sam Sepiol.
format: N records of 6 bytes:
  byte 1-2: birth date yyyyyyyd ddddmmmm (year of birth LSB - 1900)
  byte 3-6: height (float LSB)
separator 0xFF (after N records)
name1|name2|...|nameN|
*/


#include <cstdio>

int main() {
  // TODO
}
```

Here you should decode the *task02.dat*
```
JĂőč?k{î?˙John Doe|Sam Sepiol|
```
- **don't** try to copy&paste it, since some chars are not printable
- mind the endianity: on x86 numbers are little endian, i.e. 16 bit number (`uint16_t`) 1000 is encoded as `E8 03`
- hint: John and Sam are not teenagers and they are not retired
- you don't have to decode their height (it is not a tough task though)
- you **can** create any function you want (you are not limited to `main` function)