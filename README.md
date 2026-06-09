# EMG Visualisation (BITalino)

This repository contains a small project to visualize and analyze EMG signals acquired using a BITalino kit. The project includes raw recorded values and a simple Python visualization/analysis script that demonstrates filtering, rectification, smoothing, and event (flexion) detection.

## Primary files
- [visual_EMG.py](visual_EMG.py) — Real-time-like EMG processing and plotting script (uses a static recorded file).
- [all_emg_values.txt](all_emg_values.txt) — Raw recorded EMG samples exported from the acquisition session. The first line is a channel header (e.g. "A1") followed by one sample per line.

## Project Overview
- Goal: Provide a clear, reproducible pipeline to view and analyze single-channel EMG data captured with a BITalino device.
- Approach: Load raw samples, remove DC offset, apply a bandpass filter (20–450 Hz), rectify, smooth, and detect flexion events using a dynamic threshold and refractory period. The processing and plotting logic are implemented in `visual_EMG.py`.

## Data Acquisition (BITalino)
- Device: BITalino (r)evolution / BITalino kit (analog EMG channel).
- Recording: Single-channel analog EMG recorded to `all_emg_values.txt`. The file format contains a header line then one integer sample per line (see the file for example values).
- Electrode placement: Surface electrodes should be placed over the target muscle belly with an appropriate reference/ground (follow BITalino and standard EMG placement guidelines). Update placement and channel notes in this README if you have specific acquisition details.
- Safety: Ensure skin is prepared, connections are secure, and standard safety/ethical procedures are followed when recording from human subjects.

## Dependencies
- Python 3.8+ recommended.
- Required Python packages:
  - `numpy`
  - `pandas`
  - `matplotlib`
  - `scipy`

Install dependencies with pip:

```bash
python -m pip install numpy pandas matplotlib scipy
```

## Usage
1. Place `all_emg_values.txt` in the same directory as `visual_EMG.py` (already provided).
2. Adjust acquisition parameters in `visual_EMG.py` if needed (notably `sampling_rate`, `window_size`, and filter settings).
3. Run the script:

```bash
python visual_EMG.py
```

The script will open a plotting window showing the processed EMG signal and dynamically count detected flexions. When the data ends the animation stops and a summary is printed to the console.

## File format details
- `all_emg_values.txt` — Example contents: the first line is a channel label (e.g. `A1`) then subsequent lines contain integer sample values (ADC counts or scaled values depending on export). `visual_EMG.py` currently reads the file with `pandas.read_csv(..., header=None, skiprows=1)` and treats the values as a numeric array.

## Team Members
- Ghazzl Hossam Eldin
- Habiba Mamdouh
- Jumana Amr
- Malak Osama
- Menna Nabil

## Acknowledgements
- BITalino for the acquisition hardware.
- Standard signal-processing approach adapted for quick visualization and demonstration.
