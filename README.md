# EEG alpha rhythm: cleaning a real brain recording

When a person closes their eyes, a steady brain rhythm of about 10 waves a second appears at the back of the head. It's called the **alpha rhythm**. In a raw recording it is buried in noise.

In this project I took a real, public EEG recording, cleaned it, and measured how much stronger alpha gets when the eyes close. I also tested how much one cleaning choice, the **reference**, changes the answer.

## The data

- **Source:** [EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/) on PhysioNet (Schalk et al., 2004). Free and public.
- **Who:** subject 1 of 109.
- **What:** run 1 (one minute resting, eyes open) and run 2 (one minute resting, eyes closed).
- **How it was recorded:** 64 sensors on the head, 160 samples a second.

The notebook downloads the data itself, so nothing is stored in this repository.

## What the notebook does

1. Loads the two recordings and places the sensors on a standard head layout.
2. Looks at the raw signal and its spectrum before any cleaning.
3. Cleans the signal: removes 60 Hz mains hum, keeps 1 to 40 Hz, and sets the reference. It does this **both ways** (reference kept as recorded, and average reference), then compares the waves, the spectrum at five sensors (Fz, Cz, O1, Oz, O2), and the alpha ratio.
4. Compares the eyes-open and eyes-closed spectrum at the back of the head.
5. Draws a head map of where alpha grows.
6. Draws a spectrogram of the Oz sensor so you can see alpha switch on when the eyes close.

## Results

Alpha power (8 to 12 Hz), eyes closed divided by eyes open, for subject 1. A ratio of 1 would mean no change.

| Sensor | Where on the head | Reference as recorded (None) | Average reference |
|---|---|---:|---:|
| Fz | front | 3.49 | 7.86 |
| Cz | top | 4.18 | 7.25 |
| Oz | back, middle | 13.47 | 24.58 |
| O1 | back, left | 15.21 | 27.03 |
| O2 | back, right | 15.36 | 26.20 |

**What this shows:** alpha grows far more at the back of the head (over the brain's visual area) than at the front, as expected. The reference choice changes the size of the numbers a lot, by nearly 2 times, even though the pattern stays the same.

## Charts

All charts below come from running the notebook on subject 1.

**Alpha switching on.** A spectrogram of the Oz sensor at the back of the head. The bright line near 10 Hz appears the moment the eyes close (dashed line).

![Spectrogram of the Oz sensor, eyes open then eyes closed](figures/06_spectrogram_oz.png)

**Where on the head.** How much alpha grows when the eyes close, at every sensor (seen from above, nose at the top). It is strongest at the back.

![Head map of alpha growth](figures/05_head_map.png)

**The spectrum at five sensors, both references.** Eyes open (blue) vs eyes closed (orange). The gold band is alpha (8 to 12 Hz).

![Spectra at Fz, Cz, O1, Oz, O2 for both references](figures/03_spectra_each_sensor.png)

**The waves themselves.** Five seconds from each sensor. With eyes closed, the regular ripple at the back sensors is easy to see.

![Raw waves, eyes open and closed, both references](figures/02_waves_both_references.png)

More charts are in the [figures](figures) folder and in the notebook itself.

## Methods

*To be written by me: one sentence for each cleaning choice, saying what I picked and why.*

- **Mains hum (notch at 60 Hz):** _(to be written)_
- **Frequencies kept (1 to 40 Hz):** _(to be written)_
- **Reference (average):** _(to be written)_

## How to run it

**In Google Colab (nothing to install):** open [colab.research.google.com](https://colab.research.google.com), choose *File → Upload notebook*, pick `clean_real_eeg.ipynb`, and press **Shift + Enter** on each box.

**On your own computer:** you need Python 3.

```bash
pip install -r requirements.txt
```

Then open `clean_real_eeg.ipynb` in Jupyter or VS Code and run each box. The first run downloads about 5 MB of data from PhysioNet.

To try a different person, change `SUBJECT` in section 1 (any number from 1 to 109). To use the other reference in the later sections, change `REFERENCE` in section 3.

## Tools

[MNE-Python](https://mne.tools) for loading and filtering EEG, SciPy for the spectra (Welch's method), Matplotlib for the charts.

## References

- Schalk, G., McFarland, D.J., Hinterberger, T., Birbaumer, N., Wolpaw, J.R. (2004). BCI2000: A General-Purpose Brain-Computer Interface (BCI) System. *IEEE Transactions on Biomedical Engineering* 51(6):1034-1043.
- Goldberger, A. et al. (2000). PhysioBank, PhysioToolkit, and PhysioNet. *Circulation* 101(23):e215-e220.

## License

MIT. See [LICENSE](LICENSE).
