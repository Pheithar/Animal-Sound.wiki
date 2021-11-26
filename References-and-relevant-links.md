# References

## Audio Signal Classification: History and Current Techniques
```
@inproceedings{Gerhard2003AudioSC,
  title={Audio Signal Classification: History and Current Techniques},
  author={David Gerhard},
  year={2003}
}
```

This paper summarize the history and techniques used for audio classification. One of the first insights is how do we, or animals, understand sound. Humans and other vertebrates have an organ called the cochlea inside the ear that analyzes sound by spreading it out into its component sinusoids. One end of this organ is sensitive to low frequency sinusoids, and one end is sensitive to higher frequencies. When a sound arrives, different parts of the organ react to the different frequencies that are present in the sound, generating nerve impulses which are interpreted by the brain.

Ok, that's interesting, but how do we do that mathematically? Well, we can use Fourier analysis to decompose a function to its sinusoids. 

### Feature Extraction

The feature extraction in audio classification can be divided in two categories: *physical* and *perceptual*.


#### Physical features

The physical features are based on mathematical or statistical properties of a signal.

**Energy** is the more straightforward value of a signal. It can be used for detecting silence, or its range. It is usually calculated over a small window of the sound, squaring the samples and doing its square root.

**Spectral features**, or spectrogram is the time varying spectrum of the signal

#### Perceptual features

The perceptual features are those that are based on the way humans understand sound, such as pitch, timbre, or rhythm.


### Different uses of sound classification

The classification of sound can be used to solve many problems, such as *pitch detection*, *automatic music transcript* or *speech or speaker recognition*. Other useful application could be *instrument detection*, *traffic estimator in a street* or *bird call classification*.

### Classification System Requirements

Depending on the problem, more emphasis should be made on different system requirements, but the general are:

#### Features

This is the typical first step in any machine learning activity. In audio datasets, there can be a lot of redundancy, so data reduction usually is very effective, using feature extraction. It's useful to get data from each audio such as its energy, spectrogram, frequency or spectral content, among others.

### Clustering

Basic clustering algorithms are useful to help to visualize how similar or different are the audios in a dataset. It can be a problem to solve on itself.

#### Neural Networks

There exists different algorithms based on neural networks that can solve the problem. The naive approach would be to set one example of each class as reference, a map the others as how close to those are.

A more refined architecture would be using Hamming Networks, that learn to make stronger links between examples that are similar.

#### *k*-means

A simpler algorithm would be *k*-means, that for a specific *k*, it groups the data in that many clusters.

### Analysis Duration

Depending on the algorithm, it could use a fixed sound size, a variable one or only some frames of it. It's important to select relevant audio windows, so the algorithm can make use of the information.

#### Fixed analysis duration

The simpler way and more naive approach is just select a fixed size and stick to it. It may not be the best approach, but is the fastest one.

More complex algorithm can be used, like Hidden Markov models or Multi-resolution Analysis.

### Classification Depth

Classification models usually use only a few classes, because otherwise, the model may be too big and may get confuse, so, what can we do if that happens? We can do depth classification, grouping the labels in families, and then doing a classification in between.


## Animal Sound Classification Using A Convolutional Neural Network
```
@INPROCEEDINGS{8566449, 
    author={Şaşmaz, Emre and Tek, F. Boray},
    booktitle={2018 3rd International Conference on Computer Science and Engineering (UBMK)},
    title={Animal Sound Classification Using A Convolutional Neural Network},
    year={2018},
    pages={625-629},
    doi={10.1109/UBMK.2018.8566449}
}
```


# Relevant Links

## Animal Sound Dataset

Where we got the dataset we are going to use to make the classification

`https://www.gbif.org/dataset/b7ec1bf8-819b-11e2-bad2-00145eb45e9a`

