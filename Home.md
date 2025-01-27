Rubix is a family of database formats based on storing data in trees designed for embedded systems where memory is scarse.

It's divided into two main formats, each with its own application and purpose:

- `RUC`, designed to be stored in the EEPROM of embedded systems, such as the Arduino Uno -
   to achieve this, it omits several features found in more advanced versions, such as naming fields.
- `RUX`, a standard implementation of the formatm being lightweight but also flexible enough for
   relatively simple websites.