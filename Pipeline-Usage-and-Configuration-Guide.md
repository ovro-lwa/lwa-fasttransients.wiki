# Usage

## Preparing Your Data

### Detailed instructions on using `prepare_metadata.py`

The first step in using the OVRO-LWA Fast Transients pipeline is to prepare your source data in JSON format. This is done using the `prepare_metadata.py` script. This script collects metadata about your source and saves it to a specified JSON file.

**Usage:**

```bash
python src/prepare_metadata.py --file_name <file_name> --ra <RA> --dec <DEC> --dm <DM> --lo_dm <loDM> --hi_dm <hiDM> --json_file <path_to_json_file>
```

**Arguments:**

- `--file_name (-f)`: The name of the voltage beam file.
- `--ra`: The Right Ascension of the source (in degrees). Example: `180.0`
- `--dec`: The Declination of the source (in degrees). Example: `45.0`
- `--dm`: The expected Dispersion Measure of the source (in pc/cm³). Example: `30.0`
- `--lo_dm`: The lower bound of the DM range (in pc/cm³). Example: `10.0`
- `--hi_dm`: The upper bound of the DM range (in pc/cm³). Example: `50.0`
- `--json_file (-json_f)`: The path to the JSON file where the data will be saved. If the file does not exist, it will be created. Example: `data/source_metadata.json`

**Example:**

```bash
python src/prepare_metadata.py --file_name beam_data.volt --ra 180.0 --dec 45.0 --dm 30.0 --lo_dm 10.0 --hi_dm 50.0 --json_file data/source_metadata.json
```

This command prepares the metadata for a source observed at RA 180.0 degrees, Dec 45.0 degrees, with an expected DM of 30.0 pc/cm³ and a DM range of 10.0 to 50.0 pc/cm³, and saves this metadata to `data/source_metadata.json`.

## Running the Pipeline

### Step-by-step guide to running `pipeline.py`

After preparing your JSON data file, you can run the search pipeline to process the data using the `pipeline.py` script.

**Usage:**

```bash
python src/pipeline.py <path_to_json_file> <path_to_checkpoint_file>
```

**Arguments:**

- `<path_to_json_file>`: Path to the JSON file containing the metadata.
- `<path_to_checkpoint_file>`: Path to the checkpoint file to resume the pipeline. This file is used to save the state of the pipeline and resume processing if interrupted.

**Example:**

```bash
python src/pipeline.py data/source_metadata.json data/pipeline_checkpoint.json
```

This command runs the pipeline using the metadata from `data/source_metadata.json` and saves the pipeline state to `data/pipeline_checkpoint.json`.

### Explanation of each pipeline stage

1. **Conversion**: Converts voltage beam files to .fil format with appropriate channelization to minimize DM smearing effects.
   - This stage uses the `FileConverter` class to handle the conversion.
   - Important parameters like `LOW_FREQ` and `BANDWIDTH` are set here, which determine the channelization.
   
2. **RFI Filtering**: Applies RFI filtering on the `.fil` file, creating a bad channels mask.
   - This stage uses the `RFI_Filter` class.
   - The command `your_rfimask.py -v -f <filenames> -sk_sigma 4 -sg_sigma 4 -sg_frequency 15` is used, with parameters `-sk_sigma 4`, `-sg_sigma 4`, and `-sg_frequency 15`.

3. **Dedispersion**: Processes the `.fil` file to generate dedispersed data and save it as a CSV file containing candidate detections.
   - This stage uses the `TorchDedispersionProcessor` class.
   - Default parameters include `snr_threshold=4` and `boxcar_widths=[1, 2, 4, 8, 16, 32, 64]`.

4. **Visualization**: Uses HiPlot to visualize the candidate detections and save the visualization as an HTML file.
   - This stage uses the `HiPlotVisualizer` class.

### Checkpoint Structure

The pipeline saves its state to a checkpoint file, allowing one to resume processing from where it left off. Here is an example of what the checkpoint file might look like:

```json
{
  "conversion_done": true,
  "rfi_filter_done": true,
  "dedispersion_done": true,
  "hiplot_done": true,
  "output_filenames": {
    "fits_file_name": "/path/to/your/fits_file.fits",
    "hdf5_file_name": "/path/to/your/hdf5_file.hdf5",
    "fil_file_name": "/path/to/your/fil_file.fil",
    "csv_file_name": "candidates_<timestamp>.csv"
  },
  "bad_channels_file": "/path/to/your/bad_channels_file.bad_chans",
  "candidate_file": "candidates_<timestamp>.csv",
  "hiplot_file": "./candidates_<timestamp>_hiplot.html"
}
```

You can start the pipeline from an intermediate step by modifying the checkpoint file. For example, if you want to skip the conversion step, ensure that `conversion_done` is set to `true` and provide the necessary filenames in `output_filenames`. The pipeline will then start from the RFI filtering step.

## Configuration Options

### Detailed explanation of `config.ini` settings

The `config.ini` file contains paths and settings necessary for running the pipeline. Here is an example `config.ini` file and an explanation of its settings:

**Example `config.ini`:**

```ini
[Paths]
ChannelizeScriptPath = /path/to/channelize_script.py
HDF5ConversionScriptPath = /path/to/hdf5_conversion_script.py
PyTorchDedispersionPath = /path/to/PyTorchDedispersion
```

**Settings:**

- `ChannelizeScriptPath`: Path to the [script](https://github.com/lwa-project/pulsar/blob/main/writePsrfits2.py) used for channelizing the voltage beam files.
- `HDF5ConversionScriptPath`: Path to the [script](https://github.com/lwa-project/pulsar/blob/main/writeHDF5FromPsrfits.py) used for converting FITS files to HDF5 format.
- `PyTorchDedispersionPath`: Path to the [PyTorchDedispersion](https://github.com/nkosogor/PyTorchDedispersion) repository.

### Examples of different configuration setups

Depending on your environment and file locations, you may need to adjust these paths. Ensure that the scripts are accessible and executable.

**Example for a local setup:**

```ini
[Paths]
ChannelizeScriptPath = /home/user/pulsar/writePsrfits2.py
HDF5ConversionScriptPath = /home/user/pulsar/writeHDF5FromPsrfits.py
PyTorchDedispersionPath = /home/user/PyTorchDedispersion
```

### Tips for customizing the configuration to suit different datasets

- Adjust `LOW_FREQ` and `BANDWIDTH` in the `FileConverter` class according to your dataset's frequency range.
- Ensure that all script paths in `config.ini` are correct and the scripts have execute permissions.
- If you have a different RFI filtering script, update the `apply_filter` method in `RFI_Filter` class accordingly.

## Advanced Features

### Explanation of important parameters

- **RFI Filtering Parameters**:
  - `-sk_sigma 4`: Sets the sigma value to apply cutoff on for the Spectral Kurtosis filter.
  - `-sg_sigma 4`: Sets the sigma value to apply cutoff on for the Savgol filter.
  - `-sg_frequency 15`: Sets the frequency window in MHz for the Savgol filter.

- **Dedispersion Parameters**:
  - `snr_threshold=4`: Sets the signal-to-noise ratio threshold for candidate detection.
  - `boxcar_widths=[1, 2, 4, 8, 16, 32, 64]`: Sets the boxcar widths for dedispersion.
