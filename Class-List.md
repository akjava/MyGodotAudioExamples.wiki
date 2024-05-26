# Wav
## WavParser
only parse 8 or 16bit ,can't parse 32bit wav:most of pytorch generate
```
# dos save in python code
y, sr = librosa.core.load(tmp_path)
sf.write(audio_path, y, sr, subtype="PCM_16")
```
## WavSplitter
for wav split edit

## WavUtils
for wav join so far

## SppectrumToEnergy
calc spectram

## AudioUtils
check_bus_effect so far
