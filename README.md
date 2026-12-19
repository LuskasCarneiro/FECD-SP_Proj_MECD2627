# Speech Emotion Recognition Using Time and Frequency Domain Features

Signal Processing project for the **Fundamentals of Engineering and Data Science** course (FEUP | MECD), investigating whether human emotions can be classified from speech signals using time-domain and frequency-domain features.

## Participants
- Alexandre Tomás Lusquinhos Fernandes Moreira Carneiro - `202107858`
- Ana Cláudia Preto Batista - `202108234`
- Benedita Barreto da Costa Gonçalves - `202205903`
- Catarina Inês de Araújo Fernandes Ferreira Aguiar - `202205932`
- Marta Lousinha Alves Correia - `202602767`

## Project Proposal

### Objective & Research Question
The main objective of this project is to investigate whether human emotions can be identified through the analysis of speech signals.

**Main research question:**
> *Can time-domain and frequency-domain features extracted from speech signals be used to accurately distinguish between different emotional states?*

### Planned Approach
1. **Preprocessing & Exploratory Data Analysis (EDA):** Preprocess the audio recordings and analyze differences in speech characteristics across emotional categories.
2. **Feature Extraction:** Extract relevant features from both domains, including time-domain statistical measures (such as signal energy and zero-crossing rate) and frequency-domain features obtained through Fourier analysis (FFT).
3. **Classification & Evaluation:** Train machine learning classification algorithms to identify emotional states and compare the contribution of time-domain vs. frequency-domain features to classification performance, identifying which acoustic characteristics are most relevant for emotion recognition.

## Dataset: RAVDESS (Selected Subset)

### Original Dataset Structure
The **RAVDESS** (*Ryerson Audio-Visual Database of Emotional Speech and Song*, [Zenodo](https://zenodo.org/records/1188976)) contains 7,356 recordings from 24 professional actors (12 female, 12 male) across:
- **3 modalities:** Full audio-video (`01`), video-only (`02`), and audio-only (`03`)
- **2 vocal channels:** Speech (`01`) and song (`02`)
- **8 emotions:** Neutral (`01`), calm (`02`), happy (`03`), sad (`04`), angry (`05`), fearful (`06`), disgust (`07`), and surprised (`08`)
- **2 emotional intensities:** Normal (`01`) and strong (`02`) *(neutral is recorded at normal intensity only)*
- **2 statements:** `"Kids are talking by the door"` (`01`) and `"Dogs are sitting by the door"` (`02`), each repeated twice (`01`, `02`)

Each file uses a 7-part hyphenated filename encoding these attributes:
`modality-channel-emotion-intensity-statement-repetition-actor.wav`

### What We Selected
For this project, we selected only the **audio-only speech** subset (`03-01-*`), discarding video and song recordings:
- **1,440 `.wav` files** in `dataset/speech/Actor_01/` through `dataset/speech/Actor_24/` (60 recordings per actor)
- **720 male** and **720 female** recordings
- **Emotion distribution:** 192 samples each for `calm`, `happy`, `sad`, `angry`, `fearful`, `disgust`, and `surprised`; 96 samples for `neutral`
- **Intensity distribution:** 768 `normal`, 672 `strong`
- **Durations:** 2.94 s to 5.27 s (mean 3.70 s)
- **Metadata index:** [dataset/speech_metadata.csv](dataset/speech_metadata.csv) maps each file to its parsed labels, `sample_rate`, and `duration_sec`

## Audio as Data & Sampling Rate

- **Sampling rate:** All 1,440 audio files are sampled at **48,000 Hz (48 kHz)**, meaning 48,000 discrete measurements are captured every second (one sample every ~20.83 microseconds).
- **Vector representation:** Each audio file is a **1D vector (time series)** of amplitude values over time:
  - **1,435 mono files:** 1D vector of shape `(num_samples,)` (roughly 141,000 to 253,000 samples depending on clip duration).
  - **5 stereo files:** 2D array of shape `(num_samples, 2)` (two channels, which can be averaged to mono).
- **Sample values:** Each point in the vector is a **signed 16-bit PCM integer** ranging from `-32,768` to `32,767`, representing the sound wave's amplitude (air pressure displacement) at that instant (`0` represents equilibrium/silence; positive and negative values represent pressure compression and rarefaction). When loaded with libraries such as `librosa`, these integers are typically normalized to floating-point values in `[-1.0, 1.0]`.

## Project Tasks

- [x] Load and preprocess the dataset (mono conversion, normalization, silence trimming)
- [x] Exploratory data analysis (EDA)
- [x] Extract features in the time domain and frequency domain
- [x] Fit a classifier or clustering algorithm
- [x] Interpret the results and iterate

## Reproducibility

Repository:
https://github.com/LuskasCarneiro/FECD-SP_Proj_MECD2627

1. Clone the GitHub repository.
2. Install the required Python libraries:
   pip install numpy pandas scipy matplotlib seaborn librosa scikit-learn jupyter
3. Open report_v1.ipynb from the repository root.
4. Run all cells in order.
