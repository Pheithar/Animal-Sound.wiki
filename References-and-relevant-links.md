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
