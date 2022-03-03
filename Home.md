# Introduction
An audio desktop application written in C++ using the [JUCE](https://juce.com/) framework for creating music using the compositional technique [Micromontage](https://en.wikipedia.org/wiki/Sound_collage#Micromontage). The application is inspired by IRIN, created by Carlos Caires and the work of [Horacio Vaggione](https://en.wikipedia.org/wiki/Horacio_Vaggione).

The project is still in its infancy and is not functional. However I will be adding documentation about how to use it as the project progresses.

# Figure Generation

## Basic Principles
The generator creates the number of events specified. It will start by giving the first event an onset of 0ms and select a particle to go at that onset. For subsequent events it will choose a duration value (from the list of durations) and add that duration value to the previous onset to give a value for this next onset. It will select a particle to be placed at that onset.

## Configuring Settings for Figure Generation
This is a four part process:

1. Choose a strategy for creating a set of durations: Creates a list of durations that can be chosen from by the generator when it makes an event
2. Choose a strategy that the generator uses for selecting which duration to choose from the durations list when making an event
3. Choose a strategy for the generator to use for selecting which particle to place at each onset when making an event
4. Choose how many events the figure should have

# Glossary
## Figure
A collection of particles at different points in time (created by choosing settings for each of the selection strategies).

## Event
Consists of a selected particle with a given onset. A collection of events forms a figure.

## Onsets
The point in time at which a particle is placed. Measured from the start of the figure (0 ms).

## Particle
A segment of audio (clip) selected from an audio file.

## Duration
The time between one event and another in ms.

# Further reading
[Microsound](https://mitpress.mit.edu/books/microsound) by Curtis Roads.

