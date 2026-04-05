It's simple to take debug data using the `impisc` software.

**Prerequesites**: install the software using deployment scripts. Install the `impisc` package on your local computer for analysis.

You can debug either spectrum or waveform data. The data gets saved to `/data/debug`.

# Setup for both cases
Both spectrum and debug mode have the same initial setup.

0. Reset to a known state: run `stop_science` to power things off.
1. Turn on the DAQBOX and channels you want to debug, e.g.
```bash
toggle_power bias on
toggle_power 1 on
toggle_power 2 on
toggle_power 3 on
toggle_power 4 on
toggle_power daqbox on
```
2. Set the bias voltage you want e.g. `set_bias -v 38`
3. **Wait for the bias voltage to stabilize**
4. Configure the DAQBOX network: `setup_daqbox_network enp1s0`
5. Recalibrate the DAQBOX baselines: `recalibrate_daqbox`. This will take about 10 seconds.
6. Configure the DAQBOX configuration file to your liking: edit `/data/config/daqbox_config.json`.

# Cleanup for both cases
When you are done taking data, **please bzip compress your files and copy them off of the IMPISH data drive** using `scp` or `rsync`.
Then, upload them [to Google Drive](https://drive.google.com/drive/u/1/folders/1q2o4z-jazfh-qTdINI1maBsazpOK5bq6) for safe keeping.
Here is an example of how you can compress/decompress the data:
```bash
cd /data/debug

# I want all debug spectra and waveforms taken on the 89th day of 2026 from 3pm to 6pm
tar -cjvf my-data.tar.bz2 debug-{spectrum,waveform}_2026-089-{15,16,17,18}-*

# Now copy it over to your computer.
# Here is how to decompress it:
tar -xjvf my-data.tar.bz2
```

# Acquiring and reading spectrum data
1. Run the `debug_daqbox_spectrum` script with a single argument, the number of frames to save:
```bash
collection_time=60
framerate=32
num_frames=$((collection_time * framerate))
debug_daqbox_spectrum $num_frames
```
2. Copy the data to your computer for local analysis
```bash
# Files are named using udpcapture standard formatting
scp /data/debug/...
```
3. Read the data in using the `impisc` tools, e.g.
```python
import numpy as np
from impisc.et_daqbox import daq_box_api as dba

fn = "debug-spectrum_blahblah.bin"
PACKET_SIZE = 8000
with open(fn, "rb") as f:
    while True:
        data = f.read(PACKET_SIZE)
        if len(data) == 0:
            # Hit end of file
            break
        spectra.append(dba.parse_spectrum_packet(data))

spectra = np.array(spectra)
print(spectra.shape)
# Example output for 60s of data: (1920, 4, 1000)
```
The spectra are loaded into a 3D numpy array.

**To read in multiple files**, add an extra Python loop to combine them together, or use `cat` to combine the .bin files:
```bash
# Combine spectra from day 79 of the year from 4PM to 5PM UTC into a single file
cat debug-spectrum_2026-079-16-*.bin > combined.bin
```
You can read in `combined.bin` as a single file.

# Acquiring and reading waveform data
This process is largely the same but uses a different script.
`cat` can be used to combine waveform files if desired,
but usually that isn't necessary because they acquire so quickly.
1. Run the `debug_daqbox_waveform` script
```bash
num_waveforms=1024
debug_daqbox_waveform $num_waveforms
```
2. Copy the data using `scp`
3. Read in the data. Same as the snippet in step 3 above, just replace `parse_spectrum_packet` with `parse_waveform_packet`. The list will be a list of dictionaries, so you can't directly convert it into a numpy array. You will need to do some more processing to get it into a numpy array.