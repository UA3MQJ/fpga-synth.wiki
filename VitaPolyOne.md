# VitaPolyOne
## Features

* Controlled by MIDI commands
* One voice (Waveform - Saw)
* Pitch Wheel
* ADSR
* Digital OR Analog VCA

## MIDI Implementation Chart

<table>
<tr><th>Function</th><th>Sub-Fun</th><th>TX</th><th>RX</th><th>Remarks</th></tr>
<tr><td> Basic Channel </td><td> default </td><td> X </td><td> 1-16 </td><td> any channel </td></tr>
<tr><td> Basic Channel </td><td> changed </td><td> X </td><td> X </td><td>  </td></tr>
<tr><td> Note Number </td><td> </td><td> X </td><td> 0-127 </td><td> Note 8 - 12544 Hz </td></tr>
<tr><td> Velocity </td><td> note ON </td><td> X </td><td> X </td><td> note ON </td></tr>
<tr><td> Velocity </td><td> note OFF </td><td> X </td><td> X </td><td> note OFF </td></tr>
<tr><td> Pitch Bender</td><td> </td><td> X </td><td> 0-8192 </td><td> Pitch -1200..+1199 cents </td></tr>
<tr><td> Control Change </td><td> 16, 17, 18, 19 </td><td> X </td><td> O </td><td> A, D, S, R </td></tr>
</table>

O - Implemented
X - NOT implemented

## Ctrlr.com based VSTi
<img src="https://github.com/UA3MQJ/fpga-synth/blob/master/wiki/vita_poly_one_vsti.png?raw=true">

## Foto
<img src="https://github.com/UA3MQJ/fpga-synth/blob/master/wiki/vita_poly_one_photo1.jpg?raw=true">

<img src="https://github.com/UA3MQJ/fpga-synth/blob/master/wiki/vita_poly_one_photo2.jpg?raw=true">

## Audio examples

* https://soundcloud.com/vitasynth/vitasynth-saw-220-hz
* https://soundcloud.com/vitasynth/vitasynth-square-wave-440-hz
* https://soundcloud.com/vitasynth/vitasynth-noise-rnd-8bit-stereo
* https://soundcloud.com/vitasynth/vitasynth-saw-220-hz-saw-1hz-in-digital-vca
* https://soundcloud.com/vitasynth/vitasynth-8-voice-sawsqr-bach
* https://soundcloud.com/vitasynth/tiasu-colour-negative-basspitch-wheel-test

## Links
<a href="https://sites.google.com/site/analogsynthdiy/sobstvennye-razrabotki/sintezator-na-baze-plis/6-vsti/1-vita-poly">Information about the project on the site (RUS)</a>.