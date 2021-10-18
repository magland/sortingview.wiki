If you have a new spikeinterface recording and would like an old recording extractor:

```python
import sortingview as sv
R = # spikeinterface recording
recording_old = sv.WrapperRecordingExtractor(R)
```

If you have an old recording extractor and would like a new spikeinterface recording:

```python
import sortingview as sv
R = # recording extractor
recording_new = sv.create_recording_from_old_extractor(R)
```

Source code: https://github.com/magland/sortingview/tree/main/sortingview/extractors/wrapperrecordingextractor