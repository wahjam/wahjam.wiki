We are applying for [Google Summer of Code 2012](http://www.google-melange.com/)!

Interested students must get in touch via IRC or email the mentor **before** the GSoC application deadline.  We feel it is essential to chat about your project idea and get to know you before selecting students.

## Links
* [[Development]] -- our developer page to get you started
* [Google Summer of Code 2012 FAQ](http://www.google-melange.com/gsoc/document/show/gsoc_program/google/gsoc2012/faqs)
* [Google Summer of Code 2012 Timeline](http://www.google-melange.com/gsoc/events/google/gsoc2012)

## Project Ideas

### VST plugin mode
Audio software under Windows often supports the VST plugin interface.  VST can be used to send audio to one or more plugins which get a chance to process it.

VST plugin mode would allow Wahjam to run as a plugin inside another program.  This makes it possible to use Wahjam in a Digital Audio Workstation (DAW) or with effects software like GuitarRig.  VST plugin mode also makes it possible for Wahjam to work together with virtual instruments and DJing software.

This project must use the VeSTige header files and **not** the official Steinberg SDK due to licensing restrictions.  Please do not download, install, or accept the Steinberg SDK license.  Instead, look at the VeSTige header files and open source applications which make use of them.

Note that this project is mainly aimed at the Windows platform.  Linux typically uses JACK instead.

* **VeSTige headers from Ardour**: <http://viewcvs.ardour.org/index.cgi/ardour2/ardour2/branches/2.0-ongoing/vst/>
* **Issue tracker:** [Issue 23](https://github.com/wahjam/wahjam/issues/23)
* **Mentor:** Stefan Hajnoczi &lt;stefanha@gmail.com&gt;, "stefanha" on IRC

### Enhanced metronome bar with chord progression display
The metronome bar shows each beat and allows users to visually orient themselves.  This concept can be improved by displaying chords along with the beats.  This will require developing a custom Qt widget.

When a user posts something that looks like a chord progression in the chat, the metronome bar should automatically display the chords.  The chat parser should also recognize time signatures such as 4/4 and 3/4, if specified, so that chord durations can be calculated correctly.

Ikkei Shimomura has developed a HTML5 demo to demonstrate this concept, see the link below.

* **HTML5 demo:** <http://bit.ly/_FlyMeToTheMoon>
* **Issue tracker:** [Issue 36](https://github.com/wahjam/wahjam/issues/36)
* **Mentor:** Ikkei Shimomura &lt;ikkei.shimomura@gmail.com&gt;, "tea_" on IRC