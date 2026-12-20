# Christmas Lights

This project is basically a circuit using a 555 timer, where these lights will blink for a certain amount of time and then turn back on.

## SCHEME

<img width="772" height="748" alt="image" src="https://github.com/user-attachments/assets/c5592d1d-c72a-4f9b-ba4c-79eb7ee5d6f0" />

Note: If you want to see the diagram in more detail, I recommend accessing the PDF located in DOCS/

## PCB

<img width="543" height="528" alt="image" src="https://github.com/user-attachments/assets/4476c766-c651-41a6-b0c9-f13effdb7ffb" />
<img width="597" height="543" alt="image" src="https://github.com/user-attachments/assets/6fdcd4c7-f85f-4afe-b7a5-e0ac2de1831e" />
<img width="560" height="574" alt="image" src="https://github.com/user-attachments/assets/694fd735-026d-4359-8328-7ca6cb394780" />

# BOM
|Designator|Footprint                    |Quantity|Value                                        |LCSC Part #|
|----------|-----------------------------|--------|---------------------------------------------|-----------|
|C1        |CP_Radial_D5.0mm_P2.00mm     |1       |0.01uf                                       |           |
|C2        |C_Disc_D7.5mm_W2.5mm_P5.00mm |1       |0.01uf                                       |           |
|D1, D2, D3, D4, D5, D6, D7, D8, D9|LED_D3.0mm                   |9       |LED                                          |           |
|J1        |PinHeader_1x02_P2.54mm_Vertical|1       |Conn_01x02_Socket                            |           |
|R1        |R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal|1       |470                                          |           |
|R2        |R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal|1       |1k                                           |           |
|RV1       |Potentiometer_Vishay_T93YA_Vertical|1       |50k                                          |           |
|U1        |DIP-8_W7.62mm                |1       |NE555P                                       |           |
|U2        |N16                          |1       |4017                                         |           |
