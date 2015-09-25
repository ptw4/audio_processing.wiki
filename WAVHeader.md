# WAVHeader
The WAVHeader utility was designed specifically for parsing the information on the front of Resource Interchange Format files ( RIFF or RIFX ). It adds very little functionality to what ever program calls upon it, but its usefulness comes in the form of the added _WAVHEADER struct.

## Design Principals
In order to be able to parse a file's information, I spent a little bit of time looking at the format and then began designing my project. I designed the project to allow for error handling outside of the function.
### WAVE File Format
My first iteration of this program (released on 9/24/15) was built on the information retrieved from [this site](http://soundfile.sapp.org/doc/WaveFormat/). It definitely works with LPCM .wav files, but a few minor errors have shown up over the course of testing. I will begin to work on adjusting the utility to meet all of the standards detailed [here](http://www-mmsp.ece.mcgill.ca/documents/audioformats/wave/wave.html).

The first site I used did, however, have fantastic graphic representations of the file seperation, one of which I will include here:
![](http://soundfile.sapp.org/doc/WaveFormat/wav-sound-format.gif)
### Program Setup
The design for this utility came entirely with the concept of filling a header struct that that user passed in. It also adds an enum to handle endianess issues. The only function included in the header file was the main and was left to abstract away the functionality of the utility.