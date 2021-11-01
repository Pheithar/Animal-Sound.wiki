# Motivation
The primary motivation of this project is to use both sound and image manipulation to work and apply different deep learning techniques. We will implement a sequence classification model to distinguish the different families, genus or species of the data samples.


Another motivation is to create a model that provides the public and researchers with a tool for finding sounds most alike to already known sounds in nature. The model could be a helpful tool with which they can make not invasive methods of examining, classifying and identifying species.


# Background
The Animal Sound Archive \cite{GBIF:2021} by the Museum für Naturkunde Berlin is one of the oldest and most extensive databases of animal sounds worldwide. Founded in 1951 by Professor Günter Tembrock, the archive has collected sounds and data about different species in the world. The collection has more than 34000 occurrences with features like scientific name, country or area, coordinates, family, species, sounds. The sounds last between 0.5 to 5 seconds. Although the data set contains a significant number of sounds, the number of sounds per label gets rapidly smaller as the fidelity of going from genus to species increases.


A recent review \cite{DLSoundReview} by H. Purwins et al. dives into the state-of-the-art methods of deep learning for audio signal processing, detailing the terminology and used methods in the field, as well as a list of recent papers on different models and solutions in the field. 


# Milestones
Firstly, we state the problem and the goal for the project. After that, we research state-of-the-art techniques. When we have decided on the best approach, we will process the data, clean the data set, and transform the sound files to a suitable format, such as a spectrogram or waveform.

Using the processed data, we create the deep learning models for classification. We plan on making up to three models, one with \textit{CNNs}, another with \textit{RNNs}, and one that combines both in a \textit{CRNN} model based on H. Purwins et al. review \cite{DLSoundReview}.


Because of the big size of the dataset \cite{GBIF:2021}, first we will work with a subset of sounds, and if we achieve positive results, we will use more data. 

