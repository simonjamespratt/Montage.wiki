# Introduction
An audio desktop application written in C++ using the [JUCE](https://juce.com/) framework for creating music using the compositional technique [Micromontage](https://en.wikipedia.org/wiki/Sound_collage#Micromontage). The application is inspired by IRIN, created by Carlos Caires and the work of [Horacio Vaggione](https://en.wikipedia.org/wiki/Horacio_Vaggione).

The project is still in its infancy and is not functional. However I will be adding documentation about how to use it as the project progresses.

# Figure Generation

## Basic Principles
The generator creates the number of events specified. It will start by giving the first event an onset of 0ms and select a particle to go at that onset. For subsequent events it will choose a duration value (from the list of durations) and add that duration value to the previous onset to give a value for this next onset. It will select a particle to be placed at that onset.

## Configuring Settings
This is a four part process:

1. Choose a strategy for creating a set of durations: Creates a list of durations that can be chosen from by the generator when it makes an event
2. Choose a strategy that the generator uses for selecting which duration to choose from the durations list when making an event
3. Choose a strategy for the generator to use for selecting which particle to place at each onset when making an event
4. Choose how many events the figure should have

# Duration Strategies
The strategies for creating the list of possible durations the generator selects from when making events. The strategies are listed in alphabetical order. But it is worth looking at the Prescribed strategy as a starting point.

## Geometric
This strategy creates a list of durations by calculating a [geometric progression](https://en.wikipedia.org/wiki/Geometric_progression) (also known as a geometric sequence) between the start and end values (in ms) of a range (closed) with the number steps specified. The first and last values in the list are the start and end of the range respectively.

Here is how the sequence is calculated (in pseudocode) and an example:

```
// calculate the common ratio:
commonRatio = pow((rangeEnd / rangeStart), (1 / noOfSteps - 1))

// for each step (term in the sequence, starting at 0): 
for(i = 0; i < noOfSteps; i++) {
    rangeStart * pow(commonRatio, i);
}

Example:

Given
- a range of 256 to 4096
- 5 steps being required

The common ratio will be 2 and the sequence will be as follows:

0: 256 * 2^0 = 256 (2^0 = 1)
1: 256 * 2^1 = 512 (2^1 = 2)
2: 256 * 2^2 = 1024 (2^2 = 4)
3: 256 * 2^3 = 2048 (2^3 = 8)
4: 256 * 2^4 = 4096 (2^4 = 16)
```

## Multiples
Takes a list of values and multiplies each one by a base increment (in ms) to form a list of durations. The list of values can be created either by providing a (closed) range or by hand-crafting the list of values.

Here is an example using a range:

```
Given
- a base increment of 100ms
- a range of 1-3

The resulting durations list will be:

100ms (1 * 100ms)
200ms (2 * 100ms)
300ms (3 * 100ms)
```

Note that the range doesn't have to start from 1. The range start and end can be any (positive) integer (where end is > start).

Here is an example using hand-crafted values:

```
Given
- a base increment of 100ms
- a hand-crafted list of values: [2, 4, 6]:

200ms (2 * 100ms)
400ms (4 * 100ms)
600ms (6 * 100ms)
```

Hand crafting is useful when you don't want each integer in a range to be included, such as in the above example where 3 and 5 are omitted.

A **deviation factor** can be specified which allows each duration in the list to vary by a fraction between 0 and 1. Note that this is applied at the point that the _generator makes an event_, not at the point at which the durations list is produced. This is a subtle difference but important because the result of this is that the durations that are ultimately produced will vary much more. For example:

```
Given
- a base increment of 100ms
- a range of 1-3
- a deviation factor of 0.5

The resulting durations list will still be [100ms, 200ms, 300ms].

However, each time the generator actually requests a duration,
the value could be anything within the following ranges for each value:

100ms ± 50ms (100 * 0.5)
200ms ± 100ms (200 * 0.5)
300ms ± 150ms (300 * 0.5)
```

Also note that the range of deviation is the _full factor_ either side of the value, rather than _half_ of the factor either side.

## Prescribed
The simplest of the duration strategies. This allows for explicitly setting each duration value in a durations list.

# Selection Strategies
These are used for selecting items. Selection strategies are used to select durations from a duration list in order to create onsets for events and they are used to select a particle from a particle list when creating events. Most make use of probability algorithms. These are listed alphabetically. It is worth looking at the Basic strategy as a starting point.

## Basic
The most basic selection strategy. It selects items at random with equal probability of selection (uniform distribution).

## Cycle
A strategy that simply cycles through items in a list. Its default setting is to only cycle forwards through the list repeatedly. It can also cycle backwards and can be bidirectional. Some examples:

```
[1, 2, 3, 1, 2, 3...] unidirectional, forwards
[3, 2, 1, 3, 2, 1...] unidirectional, backwards
[1, 2, 3, 2, 1...]    bidirectional, starting moving forwards
[3, 2, 1, 2, 3...].   bidirectional, starting moving backwards
```

## Granular Walk
See Walk. The difference between this and Walk is that this will return fractional numbers within a sub range rather than integers. It is also configured differently. It requires the caller to provide a _deviation factor_ rather than an absolute value for the maximum step (as is the case for Walk). The deviation factor can be thought of as a fraction/proportion of the whole range (size of the list of items). Granular Walk will calculate the absolute value for the maximum step from the deviation factor supplied to it.

## Grouped Repetition
Picks an item from a list and repeats it a number of times. The strategy is provided with _groupings_ which is a list of numbers. It picks a number from the groupings list and an item to repeat. When the item has been repeated the right amount of times, it selects another number from the groupings list and another item to repeat. And so on. Each item to select and each item from the groupings must be used before either one can be repeated. In other words, both the selectable items and the groupings are using serial process (see Serial strategy).

This strategy is best explained with an example:
```
Given:
- a list to select from: [a, b, c]
- a groupings list [1, 2, 3]

The output might look like this:

[a, b, b, c, c, c] or
[a, a, b, c, c, c] or
[a, a, a, b, c, c]
```
And so on.

At the end of each of these sets, both lists have used each of their items once, so they are both due to repeat their serial process.

Notice in the above example that both the selectable items list and the groupings list are exhausted (according to serial process) at the same time. This is because both lists are the same length. If they were different lengths, their serial "cycles" would overlap.


## No Repetition
Guarantees that the last selected item will _not_ be selected next; it avoids _immediate_ repetition of items. It is equivalent to using the Periodic strategy with the chance of repetition set to 0.

## Periodic
Allows for specifying the probability that the last selected item will be selected next, in other words a way of controlling _immediate_ repetition. Setting the chance of repetition to 0 will be mean there is no chance of repetition whereas 1 will guarantee repetition. Setting it to a value between 0 and 1 will change the chance of repetition proportionately. Note that this strategy only controls immediate repetition, not the chance of repetition within a set of selections.

## Precision
Allows for specifying a [discrete probability distribution](https://en.wikipedia.org/wiki/Probability_distribution) for selecting items from a list. Needs to be provided with a "weight" value (between 0 and 1) for each of the items in list which represent their probability of selection. For example:

```
Given:
- a selectable list:                 [a, b, c, d]
- probability weights for the items: [0.4, 0.1, 0.1, 0.4]

After 10000 calls, the output might look something like:

a generated 4037 times
b generated  962 times
c generated 1030 times
d generated 3971 times
```

The sum of the values provided do not need to add up to 1 as the probability for each item is calculated as the weight given to the item divided by the sum of all weights. For example:

```
Given:
- a selectable list:                 [a, b, c, d]
- probability weights for the items: [0.75, 0.25, 0.25, 0.75]

The sum of the weights is 2

So the distribution will be calculated as w/sum:

a: 0.75 / 2 = 0.375
b: 0.25 / 2 = 0.125
c: 0.25 / 2 = 0.125
d: 0.75 / 2 = 0.375
sum: 1
```

Precision must receive values for _each_ item in the selectable list.

## Ratio
Creates a type of probability distribution for items in the selectable list. It requires that a list of numbers, to be used as _ratios_, is provided. Each item in the _ratios_ list corresponds to an item in the selectable list. Internally, the strategy then forms a final list of selectable items with the right number of entries for each selectable according to the ratios provided. An item from the final list is selected until the list is exhausted (serial process) and then the serial cycle starts again. This is best explained with an example!

```
Given:
- a selectable list: [a, b, c]
- a ratios list: [1, 2, 3]

Ratio strategy creates an internal list:
[a, b, b, c, c, c]

Items then chosen according to serial process

```

The use of the ratios gives close control over the likelihood of selection of each list item.

## Serial
This strategy follows the [Serialism](https://en.wikipedia.org/wiki/Serialism) approach. After the selection of an initial list item (which is done with equal probability for all items), subsequent calls to get an item will prevent previously selected numbers from being selected again until all other possible list items have been selected.

## Subset
Returns items from a subset of the selectable list. Given configuration for _subset min_ and _subset max_ it picks a subset size (between min and max with equal probability) and chooses (unique) values from the selectable list to populate the subset. When items are requested, it returns items from the subset (with equal probability). Here's an example:

```
Given:
- selectable list of [a, b, c, d, e]
- subset min: 2
- subset max: 4

Internally the strategy:
- chooses a size of subset: chooses 3
- chooses unique values from the selectable list to populate the subset: chooses [b, d, e]

Will then select from the subset when list items are requested.
```

Note:
* _subset min_ must be 1 or greater and not more than subset max
* _subset max_ must not be less than subset min and not exceed the selectable list length

Tip: If you don't want the Subset to have control over the subset size, you can configure subset min and max to be the same number.

## Walk
Takes a [random walk](https://en.wikipedia.org/wiki/Random_walk) through items in a list. By setting the max step, you limit the items selectable to ± max step around the last selected item. Within that sub range, there is equal probability of selection. The most basic form of Walk looks like this:

```
Given a list of [1, 2, 3, 4, 5], a max step of 1 and a starting number of 3:
The next number can only be [2, 3, 4]

The output of 10 selections might look something like this:
[3, 2, 2, 1, 2, 3, 4, 3, 3, 4]
```

Note:
* the first item is selected with equal probability from the whole list
* you cannot set a max step that is greater than the length of the list
* where the step size in either direction exceeds the ends of the list, the sub range is restricted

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

