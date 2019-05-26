### 1. Check that you have all the parts
![20190522_215049](https://user-images.githubusercontent.com/37023311/58368593-f0979a80-7ef7-11e9-955b-81932d128166.jpg)

### 2. Solder 1K resistors
![20190522_220350](https://user-images.githubusercontent.com/37023311/58368594-f1303100-7ef7-11e9-80ec-f7835a013da5.jpg)

### 3. Leave bit of resistor wire for the connection shown below
![20190522_220450](https://user-images.githubusercontent.com/37023311/58368595-f1303100-7ef7-11e9-892e-ed05e92b40b8.jpg)
The feedback resistors R4 and R5 are not needed, but the resistor leg bridges a connection needed from op-amp output back to it's negative input. This is a fix that will be corrected in next board version.

### 4. Resistor leg connection-fix
![20190522_220622](https://user-images.githubusercontent.com/37023311/58368596-f1303100-7ef7-11e9-8e9a-9bb7ef44c05b.jpg)

### 5. Solder 2.2K resistor for the pot wiper
![20190522_220707](https://user-images.githubusercontent.com/37023311/58368597-f1303100-7ef7-11e9-9a8f-a828898f7310.jpg)

### 6. Option A) Using sockets, replaceable but taller (recommended)
![20190522_224205](https://user-images.githubusercontent.com/37023311/58368614-f2f9f480-7ef7-11e9-9e80-74508b032b1d.jpg)

### 7. Option B) without sockets, non-replaceable but thinner (jump to #12)
![20190522_224304](https://user-images.githubusercontent.com/37023311/58368616-f3928b00-7ef7-11e9-809b-e69a4b9178ac.jpg)
- This for more experienced builders and maybe only for your second board.
- Funifi CiiVii is in prototype stage, there might be changes that are easier with the socket option

### 8. Solder op amp IC socket, direction marker on top 
![20190522_220958](https://user-images.githubusercontent.com/37023311/58368598-f1303100-7ef7-11e9-850d-724dd1793a11.jpg)

### 9. Place female headers, solder only one pin on each header first! 
![20190522_221224](https://user-images.githubusercontent.com/37023311/58368600-f1c8c780-7ef7-11e9-9a09-96cc080cca48.jpg)

### 10. Use clothes peg as helping hand, straighten headers
![20190522_221511](https://user-images.githubusercontent.com/37023311/58368602-f1c8c780-7ef7-11e9-929b-03aa040f03ac.jpg)

### 11. Flip board & solder the rest of the pins
![20190522_221402](https://user-images.githubusercontent.com/37023311/58368601-f1c8c780-7ef7-11e9-9048-b8c7230426fa.jpg)

### 12. Trim the middle pin and small black taps off from the mono jacks
![20190522_221803](https://user-images.githubusercontent.com/37023311/58368603-f1c8c780-7ef7-11e9-8813-97fd1981864b.jpg)
- if you chose to make the board without the sockets, solder the audio jacks and jump to #19

### 13. Snap all four pins carfully through holes and solder
![20190522_222018](https://user-images.githubusercontent.com/37023311/58368604-f1c8c780-7ef7-11e9-8c57-6814f0f628e2.jpg)

### 14. Pot-option A) Disc pot, included, slim but fiddly pins
![20190522_222452](https://user-images.githubusercontent.com/37023311/58368606-f2615e00-7ef7-11e9-9658-e347994b48f3.jpg)

### 15. Pot-option B) Trim pot, needs tool to tweak
![20190522_222646](https://user-images.githubusercontent.com/37023311/58368607-f2615e00-7ef7-11e9-93d0-c67e6f7713b2.jpg)
- Trim pot not included, source a 10K trim pot yourself

### 16. Pot-option C) Standard pot, best feel, but very tall
![20190522_222813](https://user-images.githubusercontent.com/37023311/58368608-f2615e00-7ef7-11e9-8b62-4c9e193e6e5b.jpg)
- Standard pot not included, source a 10K pot yourself, trim the mounting pins off

### 17. Disc pot pins don't match the holes quite, bend like so:
![20190522_222416](https://user-images.githubusercontent.com/37023311/58368605-f2615e00-7ef7-11e9-94af-a42a3d525a35.jpg)

### 18. Add tape behind disc pot metal plate as protection
![20190522_223048](https://user-images.githubusercontent.com/37023311/58368609-f2615e00-7ef7-11e9-9898-cd1fbb693134.jpg)

### 19. Solder pins to the two breakout boards. !! Notice the correct side !! 
![20190522_223703](https://user-images.githubusercontent.com/37023311/58368611-f2f9f480-7ef7-11e9-9c8d-6f1bdef512de.jpg)
- The black microcontroller board: Pins on the front side (side that has the components)
- The red DAC board: Pins on the back side (side without components)
- As with headers solder only one pin first & double check that pins on correct side, solder the rest
- If you chose not to use sockets, solder the parts in this order:
- Solder the TL072 op-amp first, pay attention to the direction, backside, dot facing up
- The MCP4725 DAC next, place it over the op-amp, solder facing towards the mono jacks
- Check here that the pot and pot resistor are in place
- The Digispark breakout board last, place over pot resistor, USB port pointing out

### 20. After soldering the pins, you can remove the black plastic (optional)
![20190522_224113](https://user-images.githubusercontent.com/37023311/58368613-f2f9f480-7ef7-11e9-8a41-67ddaf98f209.jpg)
- If you do this, trim also couple of millimeters of each leg
- This slims the thickness a bit

### 21. Plug the breakout boards on their correct places & your are done!
![20190522_224228](https://user-images.githubusercontent.com/37023311/58368615-f3928b00-7ef7-11e9-998f-dd63a359e335.jpg)

------------

### 22. Testing guide
(TBD)