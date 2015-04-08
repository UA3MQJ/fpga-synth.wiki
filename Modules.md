* <a href="https://github.com/UA3MQJ/fpga-synth/wiki/Single_button">Single button</a>
* <a href="https://github.com/UA3MQJ/fpga-synth/wiki/Switch">Switch</a>
* <a href="https://github.com/UA3MQJ/fpga-synth/wiki/Led">Led</a>
* <a href="https://github.com/UA3MQJ/fpga-synth/wiki/Single_7-segment_display">Single 7-segment display</a>
* <a href="https://github.com/UA3MQJ/fpga-synth/wiki/MIDI_In">MIDI In</a>
* <a href="https://github.com/UA3MQJ/fpga-synth/wiki/1Bit_Audio_out">1Bit Audio out</a>
* <a href="https://github.com/UA3MQJ/fpga-synth/wiki/VCA">VCA</a>

# FPGA modules
## Generators

<table>
<tr><th> Monule Name </th><th> CLK </th><th> Function </th><th> Cells </th><th> MEM </th><th> MUL </th><th> Fmax/Restricted Fmax on C iv</th><th> Comment </th></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/dds32.v">dds32.v</a></td><td>Yes</td><td>DDS generator 32 bit in / out </td><td>44</td><td>-</td><td>-</td><td>236.97 МГц / 236.97 МГц</td></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/note2dds.v">note2dds.v</a></td><td>Yes</td><td>Note (0..127) to dds32 adder converter</td><td>120</td><td>-</td><td>-</td><td>453 МГц / 250 МГц</td><td> Лог схема с памятью (currrent stable)</td></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/note2dds_3st_gen.v">note2dds_3st_gen.v</a></td><td>Yes</td><td>Преобразование значения ноты 0..127 для входа dds32</td><td> 127</td><td>-</td><td>-</td><td>453 МГц / 250 МГц</td><td>Получилась лог схема с памятью</td></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/note2dds_2st_gen.v">note2dds_2st_gen.v</a></td><td>Yes</td><td>Преобразование значения ноты 0..127 для входа dds32</td><td> 205</td><td>-</td><td>-</td><td>453 МГц / 238 МГц</td><td>Получилась лог схема с памятью </td></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/note2dds_1st_gen.v">note2dds_1st_gen.v</a></td><td>Yes</td><td>Преобразование значения ноты 0..127 для входа dds32</td><td>44</td><td>4096</td><td>-</td><td>449 МГц / 238 МГц</td><td>Получилась память </td></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/note_pitch2dds.v">note_pitch2dds.v</a></td><td>Yes</td><td>Note (0..127) + pitch (0..8192) to dds32 adder converter</td><td>266</td><td> - </td><td>-</td><td>66 МГц / 66 МГц</td><td> Данные из модуля note2dds.v (currrent)</td></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/note_pitch2dds_2st_gen.v">note_pitch2dds_2st_gen.v</a></td><td>Yes</td><td>Преобразование значения ноты 0..127 + pitch для входа dds32</td><td>364</td><td> - </td><td>-</td><td>91 МГц / 91 МГц</td><td> задержка в 5 клок (последовательный) </td></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/note_pitch2dds_1st_gen.v">note_pitch2dds_1st_gen.v</a></td><td>Yes</td><td>Преобразование значения ноты 0..127 + pitch для входа dds32</td><td>590</td><td>-</td><td>-</td><td>54 МГц / 54 МГц</td><td> задержка в 1 клок, но большой и 54 МГц (на грани) </td></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/adsr32.v">adsr32.v</a> (alpha)</td><td>Yes</td><td> ADSR генератор 32 битные входы и один выход</td><td>167</td><td>-</td><td>-</td><td>107.32 МГц / 107.32 МГц </td></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/lin2exp.v">lin2exp.v</a></td><td>no</td><td> Преобразователь значения контрола 0..127 в 32 бита для входа ADSR. Кусочно-линейный. </td><td>333-429</td><td>-</td><td>-</td><td>439.75 МГц / 250 МГц</td><td>recommended not to apply </td></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/lin2exp_t.v">lin2exp_t.v</a></td><td>no</td><td> Преобразователь значения 0..127 в 32 бита для входа ADSR. Табличный (if-elseif). </td><td>115</td><td>-</td><td>-</td><td>?</td><td>recommended not to apply </td></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/rnd1.v">rnd1.v</a></td><td>Yes</td><td>RND gen 1 bit</td><td>32</td><td>-</td><td>-</td><td>728 МГц / 250 МГц</td><td> </td></tr>
<tr><td> <a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/rnd8.v">rnd8.v</a></td><td>yes</td><td>RND gen 8 bit</td><td>250</td><td>-</td><td>-</td><td>622 МГц / 250 МГц</td><td> </td></tr>
</table>

## DAC
<table>
<tr><th> Monule Name </th><th> CLK </th><th> Function </th><th> Cells </th><th> MEM </th><th> MUL </th><th> Fmax/Restricted Fmax on C iv</th><th> Comment </th></tr>

<tr><td><a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/pwm8dac1.v">pwm8dac1.v</a></td><td> Yes </td><td>  8 -> 1 PWM D/A converter Fdiscr = CLK/256 </td><td> 17</td><td> - </td><td> - </td><td> 194 МГц / 194 МГц </td><td> recommended for use </td></tr>

</table>

## MIDI_IN 
<table>
<tr><th> Monule Name </th><th> CLK </th><th> Function </th><th> Cells </th><th> MEM </th><th> MUL </th><th> Fmax/Restricted Fmax on C iv</th><th> Comment </th></tr>
<tr><td><a href="https://github.com/UA3MQJ/fpga-synth/blob/master/modules/midi_in.v">midi_in.v</a></td><td> Yes </td><td> MIDI message decoder </td><td> ? </td><td> ? </td><td> ? </td><td> ? МГц / ? МГц </td><td>  </td></tr>
</table>
