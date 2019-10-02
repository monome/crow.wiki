A collection of FAQ, to supplement the existing documentation.

### What does it mean that crow is "event-based"?

crow is a blank slate, so it requires instructions to know what you’d like it to do at any given moment. You can automate these instructions by telling crow “please emit 3.33 volts from your first output.” crow is designed to listen to a specific scripting syntax. Messages to crow must fit a format that crow expects, e.g.:

`crow.output[1].volts = 3.33`

This command tells crow “please emit 3.33 volts from your first output”. There are currently a few things that know how to talk to crow (norns, druid, and the Max/M4L toolkit), but this is certainly not a widely adopted standard.

Using one of these tools, though, you could:
- live-code it through Druid, typing instructions to crow in real time
- create a Max patch that send these instructions to crow on demand / as a sequence of events (a version of live-coding without the command line)
- write a norns app that tells crow to wait for triggers at its inputs to create different types of LFOs
- you can upload a full script to crow so that it knows what it’s meant to do when it's not connected to a computer or norns, and it would just await external triggers (like control voltage at its inputs)

### Can I use [x thing] to control crow?

Since crow requires a specific communication syntax, it requires some sort of layer between the thing you want to use to control crow and crow itself.

For example, if you like to use a specific app on your laptop for live-coding, plugging crow into your laptop while running the app will not suddenly translate MIDI to CV. crow won't even show up as a "MIDI device." However, you *could* use the [crow] Max object's help file to package a translator between them. Or you could route the MIDI from your live-coding app into Ableton Live 9/10 Suite and use the Max for Live toolkit to perform this translation.

### Can crow make sound?

Not currently. You *can* tell it to run very fast LFO's from its outlets, into audio rate, but this creates instability. For the best experience with crow, consider its outputs to be control-rate generators.

### What is crow's sample rate?

crow internally generates signals at 48kHz (though the user doesn’t have direct access to these samples). crow reads inputs at 1.5kHz.

### Can I control two or more crows at the same time from norns or M4L?

Not currently, though it is being actively explored. Both norns and the M4L toolkit communicate with one crow at a time, though you *can* read the two inputs, transmit data over i2c, **and** control all four outputs on a single crow simultaneously.