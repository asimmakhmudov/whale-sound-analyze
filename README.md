# Ocean Mammals Sound Dataset Analysis

A comprehensive analysis of whale and marine mammal vocalizations using audio processing and machine learning techniques.

## Overview

This project focuses on analyzing whale sounds from various marine mammal species. The analysis includes audio processing, visualization of spectrograms, and acoustic feature extraction to understand the unique vocal characteristics of different ocean mammals.

## Dataset

The dataset contains high-quality audio recordings of 11 different whale and marine mammal species:

### Species Included:
- **Minke Whale** (*Balaenoptera acutorostrata*) - 38.73 seconds, 8kHz
- **Humpback Whale** (*Megaptera novaeangliae*) - 54.58 seconds, 8kHz
- **North Atlantic Right Whale** (*Eubalaena glacialis*) - Two recordings (13.09s & 26.6s), 8kHz
- **Blue Whale** (*Balaenoptera musculus*) - 92.97 seconds, 8kHz
- **Killer Whale/Orca** (*Orcinus orca*) - 53.5 seconds, 44.1kHz
- **Sei Whale** (*Balaenoptera borealis*) - 7.98 seconds, 8kHz
- **Pilot Whale** (*Globicephala spp.*) - 29.78 seconds, 22.05kHz
- **Sperm Whale** (*Physeter macrocephalus*) - 6.37 seconds, 48kHz
- **Northern Bottlenose Whale** (*Hyperoodon ampullatus*) - 5.9 seconds, 48kHz
- **Fin Whale** (*Balaenoptera physalus*) - 13.84 seconds, 8kHz

**Dataset Source**: The dataset is available on Kaggle at: [https://www.kaggle.com/datasets/asimmahmudov/whale-sounds-dataset/data](https://www.kaggle.com/datasets/asimmahmudov/whale-sounds-dataset/data)

## Technical Analysis

The project utilizes several Python libraries for audio analysis:

### Libraries Used:
- **librosa** & **librosa.display** - Audio analysis and visualization
- **torchaudio** - PyTorch audio processing
- **pandas** & **numpy** - Data manipulation and numerical computing
- **matplotlib** & **seaborn** - Data visualization
- **scipy.signal** - Signal processing
- **IPython.display** - Interactive audio playback

### Analysis Features:
- Audio file metadata extraction (duration, sampling rates)
- Spectrogram generation and visualization
- Audio feature analysis
- Interactive audio playbook capabilities
- Cross-species acoustic comparison

## File Structure

```
ocean-mammals-sound-dataset/
├── whale-sound-analyze.ipynb    # Main analysis notebook
├── whale-sounds/
│   └── whale-sounds-wav/        # Audio files directory
│       ├── minke-whale-balaenoptera-acutorostrata.wav
│       ├── humpback-whale-megaptera-novaeangliae.wav
│       ├── north-atlantic-right-whale-eubalaena-glacialis-1.wav
│       ├── blue-whale-balaenoptera-musculus.wav
│       ├── killer-whale-orcinus-orca.wav
│       ├── sei-whale-balaenoptera-borealis.wav
│       ├── pilot-whale-globicephala-spp.wav
│       ├── sperm-whale-physeter-macrocephalus.wav
│       ├── northern-bottlenose-whale-hyperoodon-ampullatus.wav
│       ├── fin-whale-balaenoptera physalus.wav
│       └── north-atlantic-right-whale-eubalaena-glacialis-2.wav
├── README.md
└── .gitignore
```

## Getting Started

### Prerequisites
```bash
pip install librosa pandas numpy matplotlib seaborn scipy torch torchaudio ipython
```

### Usage
1. Clone this repository
2. Download the dataset from Kaggle (link above)
3. Extract audio files to the `whale-sounds/whale-sounds-wav/` directory
4. Run the Jupyter notebook `whale-sound-analyze.ipynb`

## Key Insights

- The dataset includes diverse sampling rates ranging from 8kHz to 48kHz
- Recording durations vary significantly from 5.9 seconds to 92.97 seconds
- Different whale species exhibit unique acoustic patterns and frequency ranges
- The blue whale recording is the longest at nearly 93 seconds
- Higher frequency sampling (48kHz) is used for species like sperm whales and bottlenose whales

## Applications

This analysis can be used for:
- Marine biology research
- Acoustic monitoring of whale populations
- Machine learning classification of whale species
- Understanding marine mammal communication patterns
- Conservation efforts through acoustic tracking

## Contributing

Contributions are welcome! Please feel free to submit issues, feature requests, or pull requests.

## License

This project is available for educational and research purposes. Please refer to the original dataset license on Kaggle for specific usage terms.

## Acknowledgments

- Dataset provided by marine biology research institutions
- Audio processing capabilities powered by librosa and torchaudio
- Kaggle platform for dataset hosting and distribution
