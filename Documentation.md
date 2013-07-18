# Work in progress - feel free to contribute

# Overview

Wahjam lets you join jam sessions with other musicians.  It works like online games where you choose a server and then play with other people who are logged in.

_TODO image showing a jam session with central server and several connected users._

## Intervals
The internet is not fast and reliable enough for real-time jamming, so Wahjam works in intervals.  You hear what other users played last interval.  If you think about this you will realize that every user experiences the jam slightly differently because they hear what other users played last interval.

_TODO image showing how you hear remote audio from the last interval._

Intervals work well and feel natural because music is played at a fixed tempo and time signature.  Normally an interval will be several bars long, enough for a complete chord progress or drum pattern.  As long as users stay in the same key the jam will sound "right".

Every jam session has a tempo in beats per minute (BPM) and an interval length in beats per interval (BPI).  Users can vote on these settings during the jam so it is possible to change the pace.

# Installing Wahjam

_TODO_

## Linux
### From the github repository
Use your package manager to install git and qt4 (make sure you have the ``qmake`` tool installed), and then issue the following commands :

``$ git clone https://github.com/wahjam/wahjam.git``

``$ cd wahjam``

``$ qmake``

``$ make``

``$ sudo make install``

# Configuring audio

_TODO_

# Managing audio channels

_TODO_

# Chatting and voting

_TODO_