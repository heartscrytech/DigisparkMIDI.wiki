There's obviously some stuff missing from this v-usb driver... One lots of testing. Currently we have been able to use if for basic midi communication to my macbook, iPhone and iPad (over a camera connection kit). In an attempt to keep this libraries footprint as small as possible some things are left out.

What I see as needed so far:
1. MIDI in... it should be able to handle midi incoming messages.
> This should be relatively easy.
2. Proper sending of byte packets. (Realtime?)
