
Response Body Brake-down :

Example: 
`$M>\x15v\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\xe3`

Deconstruction:

`$M` = preamble

`>`  = direction

`\x15` = Length (21 bytes)

`v` = Type (118 MSP_WP)

You can get all the definitions of the codes [here](https://github.com/iNavFlight/inav/blob/master/src/main/msp/msp_protocol.h).

`\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00` = payload

`\xe3` = checksum

How To extract data from the payload:
If you want to decode the payload the first step you have to look at the [iNav MSP code](https://github.com/iNavFlight/inav/blob/03a5c1922a7c06e18d33de9d0cc09c709b37fcc6/src/main/fc/fc_msp.c) and search for the type of message you want to receive (in this example code 118, i.e. MSP_WP).

You'll find code like this:
````
sbufWriteU8(dst, msp_wp_no);   // wp_no
sbufWriteU8(dst, msp_wp.action);  // action (WAYPOINT)
sbufWriteU32(dst, msp_wp.lat);    // lat
sbufWriteU32(dst, msp_wp.lon);    // lon
sbufWriteU32(dst, msp_wp.alt);    // altitude (cm)
sbufWriteU16(dst, msp_wp.p1);     // P1
sbufWriteU16(dst, msp_wp.p2);     // P2
sbufWriteU16(dst, msp_wp.p3);     // P3
sbufWriteU8(dst, msp_wp.flag);    // flags
````

sbufWriteU**8** means that iNav going to write **8 bits** (**1** byte) to the serial bus, so you can read it in python with:
`wp_no = int.from_bytes(self._controller.read(1), byteorder='little', signed=False)`




