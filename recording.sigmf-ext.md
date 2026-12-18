# Recording SigMF Extension

## Namespace and version

`recording`, version `0.1.0`.

This extension describes how and under what conditions a SigMF Recording was made: the SDR and platform, sample representation, capture settings, controller label, environment and synchronized companion. Global fields describe the recording; capture fields describe the applicable capture segment within it.

Register the extension in `global.core:extensions`:

```json
{"name": "recording", "version": "0.1.0", "optional": true}
```

All fields are optional. Omitted fields are unspecified. Standard SigMF readers may ignore the extension.

## Global fields

| Field | Type | Meaning |
| --- | --- | --- |
| `recording:sdr_manufacturer` | string | Manufacturer of the SDR that produced this recording's IQ samples. |
| `recording:sdr_model` | string | Model of that SDR. |
| `recording:platform` | string | Name of the recording platform in which the SDR was integrated. |
| `recording:sdr_native_sample_format` | string | Native sample-representation identifier, interpreted using the definitions below. Standard storage type and endianness are specified by `core:datatype`. |
| `recording:sdr_valid_bits_per_component` | unsigned integer | Valid representation bits per I or Q component, including the sign bit. This describes sample representation, not measured effective number of bits (ENOB). |

Native format `SC16_Q11` is the bladeRF representation of interleaved I then Q, with signed 16-bit integers and 11 fractional bits. Divide each stored component by 2048 to obtain its normalized value. The number of valid representation bits is specified separately.

## Capture fields

The following fields belong to each applicable object in `captures`.

| Field | Type | Meaning |
| --- | --- | --- |
| `recording:sdr_agc_enabled` | boolean | Whether the AGC of the SDR that produced this capture was enabled. |
| `recording:sdr_configured_rf_bandwidth_hz` | unsigned integer | RF bandwidth configured for the SDR, expressed as nominal total complex (two-sided) receive bandwidth in Hz. This is a configured setting, not a measured filter bandwidth or calibrated frequency response. |
| `recording:sdr_trigger_role` | string | Hardware-trigger state and role of the SDR for this capture. Allowed values: `disabled` (hardware triggering was not used), `master` (the SDR issues the trigger), and `slave` (the SDR responds to the trigger). |
| `recording:controller_datetime` | string | Controller-recorded UTC date/time label for this capture, in ISO 8601 form ending in `Z`. It is a controller label, not a hardware timestamp or calibrated first-sample UTC time. |
| `recording:scenario` | string | Environment in which this capture was acquired. `open_sky` denotes an outdoor capture with open-sky visibility; other values are producer-defined and not standardized by this version. |
| `recording:paired_recording` | string | Relative path to the companion `.sigmf-data` file acquired in the same synchronized capture. The link identifies the companion recording through its data filename and matching metadata basename. The link does not by itself define a sample-level alignment between the two recordings. |

An omitted `recording:sdr_trigger_role` is unspecified; it does not mean `disabled`. `recording:paired_recording` is optional and independent of the hardware-trigger state: its presence does not imply hardware triggering, and a `master` or `slave` role does not require a distributed companion recording. Include the link only when the synchronized companion is identified and included.

Companion paths are resolved relative to the directory containing the `.sigmf-meta` file. They must identify files inside the dataset package.

The RF-bandwidth convention must retain the same meaning for every SDR. If an SDR's bandwidth setting does not have this meaning, or its meaning is unknown, omit the field.

## License

CC BY-NC-ND 4.0: https://creativecommons.org/licenses/by-nc-nd/4.0/
Attribution: SPCOMNAV research group, Universitat Autònoma de Barcelona (UAB).
