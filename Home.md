# Introduction
An audio desktop application written in C++ using the [JUCE](https://juce.com/) framework for creating music using the compositional technique [Micromontage](https://en.wikipedia.org/wiki/Sound_collage#Micromontage). The application is inspired by IRIN, created by Carlos Caires and the work of [Horacio Vaggione](https://en.wikipedia.org/wiki/Horacio_Vaggione).

The project is still in its infancy and is not functional. However I will be adding documentation about how to use it as the project progresses.

# Principles of Figure Generation
Selection strategies for choosing which particles to display at points in time (onsets). It requires 4 parts:

1: Choose a strategy for creating a set of durations: Creates a list of durations to be chosen from.
2: Choose a strategy for selecting which duration to choose from the durations list
3: Choose a strategy for selecting which particle to place at each onset
4: Choose how many events the figure should have

How it works:
The generator creates the number of events specified. It will start by giving the first event an onset of 0ms and select a particle to go at that onset. For subsequent events it will choose a duration value (from the list of durations) and add that duration value to the previous onset to give a value for this next onset. It will select a particle to be placed at that onset.


Particle selection strategies

Glossary:
Figure: A collection of particles at different points in time (created by choosing settings for each of the selection strategies).
Event: Consists of a selected particle with a given onset. A collection of events forms a figure.
Onsets: the point in time at which a particle is placed. Measured from the start of the figure (0 ms)
Particle: a segment of audio (clip) selected from an audio file.
Duration: the time between one event and another in ms.

# Further reading
[Microsound](https://mitpress.mit.edu/books/microsound) but Curtis Roads

