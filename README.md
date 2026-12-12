# *sdr-demod*

this is a software defined radio (sdr) demodulation engine written in python. It captures raw complex I/Q (In phase and quadrature) radio samples (either streamed from some sdr like rtl-sdr or read from raw binary .iq files ) and demodulates them to real time audio output.

## Features
- supports AM, NFM, and USB as demodulation modes.
- Demodulation could be done from live hardware (real time rtl-sdr captures via pyrtlsdr) or pre recorded .iq binary sample stream.
- Includes inbuilt test function (generate_synthetic_iq.py) which makes artificial IQ test signals for testing without sdr or samples.

## Requirements and Instalation
### Prerequities
- Python 3.9+
- RTL-SDR driver (librtlsdr) -only if streaming live signal from rtl-sdr

### Installation
Clone the repo and install requied packages

```git clone https://github.com/amphionjolly/sdr-demod.git
cd sdr-demod
pip install -r requirements.txt
```

## ***How to Use***

### 1. Offline Testing
To test without sdr hardware. Artificial I/Q smaples are generated and then its demodulated.

**Step 1:** Generate the synthetic IQ test file
```# Generate 5 second NFM test signal
python generate_synthetic_iq.py --mode NFM --output test_nfm.iq --duration 5

# Generate 5 second AM test signal
python generate_synthetic_iq.py --mode AM --output test_am.iq --duration 5
```

**Step 2:** Demodulate the test file
```# Demodulate NFM test file
python main.py --source file --file test_nfm.iq --mode NFM

# Demodulate AM test file
python main.py --source file --file test_am.iq --mode AM
```

### 2. Live streaming using RTL-SDR
Plug in yourrtl-sdr dongole and tune to live radio freqs

```# Listen to 2-meter VHF (NFM)
python main.py --source live --mode NFM --freq 145500000

# Listen to ATC Comms (AM)
python main.py --source live --mode AM --freq 118100000

# Listen to upper sideband transmissions (USB)
python main.py --source live --mode USB --freq 14230000
```

### 3. Playing pre recorded .iq files
```python main.py --source file --file [path/to/recording.iq] --mode NFM
```

## CLI Options
Means for you to use it with values you wish

| Option | Values | Default | Description |
| :-- | :-- | :-- | :-- |
| `--mode` | `NFM`, `AM`, `USB` | `NFM` | Demodulation mode to apply to input signal |
| `--source` | `file`, `live` | `file` | The signal source |
| `--file` | `[path located]` | - | Path to the target .iq file (required when source is file) |
| `--freq` | `[Hz]` | `145500000` | Centre frequency in hertz (required when source is live) |
| `--rate` | `[SPS]` | `2400000` | IQ sample rate in samples per second (default is 2.4 MSPS) |
| `--output` | [path/file] | - | The file where the generated test file is to be saved |
| `--duration` | [seconds] | - | Duration in seconds of the test file to be generated |
| `--snr` | [decibels] | 25 | Signal to Noise ratio in dB |


*:)*
