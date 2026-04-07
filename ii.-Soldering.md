## Items needed

| quantity | item |
| :---: | :--- |
| 1 | [PCB](https://github.com/gobos12/WhirlyBird-Toolkit/tree/main/pcb) |
| 2 | [2.54mm Single-Row Female Header Pin Strips](https://www.amazon.com/Ferwooh-Single-Straight-Connector-Spacing/dp/B0CZ6X313F/ref=sr_1_3?crid=US6WIFSIQTS5&dib=eyJ2IjoiMSJ9.my1z_XJlQFrNgZNH_tsevyGhxeroAV_GrkD1v3mq-l-EtsahWNXy2TYaM2TueWiXIDbtKy9RF10F2vGIqxGueubjk3En9PzsK2_oeBqGFjwHsGdqLyPLcikoTg2ANkXN_g8WdcjjoyTeeryDb4otbrD2F5QHT2PJKgQyjCGpXa6SZMMkIlxcRjw1wPptoLG6zMM7mcuKuWqJP4NXeIcb2OjA8s97SKZz4DDHVEWzmgjvkw1qmWaES9VPLUnLilbyCV_p81nJ3X8RusqQmU8BwwvGcwFrQOUZLhRq6JdRYls.f7Wraln_ea3LBTK5WRglxtBS-fjCMrcivr5IJiikoDI&dib_tag=se&keywords=female+header+pins&qid=1771975816&s=industrial&sprefix=female+header+pins%2Cindustrial%2C179&sr=1-3)|
| 1 | 100uF Capacitor |
| 4 | [5mm 2-pin Screw Terminals](https://www.amazon.com/Tnisesm-0-2inch-Terminal-Connector-Spliced/dp/B088LVP6ML/ref=sr_1_5?crid=2JHLIBVCDG65J&dib=eyJ2IjoiMSJ9.uQWsEzYFsjbim6P-C0iVRhltuyg3Qi4wRKIrcxJHQj2P0w06UqYR9yRPdl65Ua0Oay9BXFHDb06CfmU8Dh3l3fmSlw9Lfz2Wy7yRyYN_bo9Xwq2ywzY-6kGMNt5ecmybu5dN3zEpsA8MWSB5ytyjjqQD3XvefpVzNYZRwhSUME3e0j3-HDxj5OBJmwYRzkuY_7IcNmfaA5oMKRFW3KKznmXk4cDesE0lDxay1eDXXFU.JoD7I1hehTal983xVOpgVHRy8pKQZHxs1wmdawMyD-I&dib_tag=se&keywords=screw%2Bterminal%2Bblocks&qid=1770930406&sprefix=screw%2Bterminal%2Bblock%2Caps%2C183&sr=8-5&th=1) |
| 1 | [3.7V LiPo Battery](https://www.amazon.com/Qimoo-Battery-Rechargeable-Connector-Electronic/dp/B0FD9YVMFD?crid=XCMUUT7F5ROK&dib=eyJ2IjoiMSJ9.LQrz--URpZx6ojiXnBfkT5dxW-rYGFQZPDnXYz9ZRg-s-_oW2mUGM3jTQoAgLM6EUotagxdHPH1um8F6gsMSifbHO_dFFk-yEIZb8LQolinoTGKyZBQAS1slm5uvI6UgwkRfUT_AYwScyGfBj-Lm6Y-PXNc37v5niHnW9zqX665F-UsyYA1_pd2_SAuBxApSfkidhfFCJReb8lISe0H_RZf2SnDXBiuK2wPifT2MZyB5cL-_t8L98wENhFnmpv-J61ug28_Ldt-dQUJF7ZEoeFtcEp5ORkDdrHVW4CQKzCQ.1QkCOfdDtTsxGonJ7VK7t7PfX51hz06INeRsSmR1dus&dib_tag=se&keywords=3.7v%2Blipo&qid=1770931209&sprefix=3.7v%2Blipo%2Caps%2C179&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1) |
| 1 | [Mini (6mm) Toggle Switch](https://www.amazon.com/mxuteuk-Terminal-Position-Miniature-Dashboard/dp/B07QGDDTWJ/ref=pd_sbs_d_sccl_2_1/139-9856564-1198653?pd_rd_w=umcOw&content-id=amzn1.sym.aa738fbd-ad05-4d11-aae2-04b598db6305&pf_rd_p=aa738fbd-ad05-4d11-aae2-04b598db6305&pf_rd_r=2WQNNWQ4BCT5EGK425KF&pd_rd_wg=sFPeU&pd_rd_r=c9e71925-c088-4457-ae88-e16b0ed30ecc&pd_rd_i=B07QGBW6XZ&th=1) |
| 4 | 1.5mm Heat Shrink|

## Tools needed
- Soldering iron
- Heat gun
- Wire cutters

## Instructions

There are 11 separate components to solder onto the PCB: six female header pin strips, four 2-pin screw terminal blocks, and one 100uF capacitor. Everything should be soldered to the top of the board.

### Header pins

Use a wire cutter to break up the female header pins to fit the holes on the PCB. The lengths are broken down below: 

- ESP32 Microcontroller: 1 × 12 pins, 1 × 16 pins
- Stepstick: 2 × 8 pins
- DRV8874: 2 × 7 pins

> [!TIP]
When soldering the header pins to the board, temporarily insert them into the corresponding component to ensure perfect alignment. Solder the four corners first with the component in place, then remove the component before completing soldering to minimize the risk of overheating any sensitive electronics. 

<div align="center">
<img alt="headers_with_arrows" src="https://github.com/user-attachments/assets/09dede52-a983-492b-9cc9-453aaa584618" width=500px>
</div>

### Screw terminals

The screw terminals should be facing outwards. 

### Capacitor

Make sure that the polarity of the capacitor matches the polarity on the board before soldering. The capacitor should be soldered as close to the board as possible. 

<div align="center">
<img alt="capacitor" src="https://github.com/user-attachments/assets/f483ed43-8210-4460-b36c-86ec13a49695" width=500px>
</div>

### Lipo Battery

To add an on/off switch, connect the toggle switch in series with the battery's positive (red) wire. Cut the red wire in half, then solder the wire from the battery to the outer pin of the switch ("off") and the wire leading to the JST connector to the center pin of the switch ("on"). Cover the soldered connections with heat shrink for protection. The switch should look like this: 

<div align="center">
<img alt="lipo_switch" src="https://github.com/user-attachments/assets/1aa27e87-3928-4a3c-8cd4-0655912aa766" width=500px>
</div>

> [!CAUTION]
Check the polarity of the JST connector on the microcontroller before connecting the LiPo battery. If the polarity of the battery does not match the polarity of the MCU, then swap the wires in the male JST connector on the battery. Visit [this Digikey blog](https://www.digikey.com/en/maker/blogs/2025/reversing-the-polarity-on-lipo-battery-jst-connectors) for detailed step-by-step instructions on flipping the polarity of JST connectors. 

***
The final PCB should look like this:

<div align="center">
<img alt="headers_no_comps" src="https://github.com/user-attachments/assets/599b3753-d886-409d-aba2-f156a48e5a22" width=400px>
<img alt="headers_with_comps" src="https://github.com/user-attachments/assets/01248206-597b-47c5-865c-704e59dc6202" width=400px>
</div>
