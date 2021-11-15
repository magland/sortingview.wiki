To use the new spikesortingview GUI, use one of the following two methods.

## First method

```python
W = # workspace
recording_id = # recording id within the workspace
sorting_id = # sorting_id within the workspace

# set authorized curators
W.set_sorting_curation_authorized_users(sorting_id=sorting_id, user_ids=['example@gmail.com'])

url = W.experimental_spikesortingview(recording_id=recording_id, sorting_id=sorting_id, label='Test workspace', include_curation=True)
print(url)
```

## Second method (more control)

See: https://github.com/magland/sortingview/blob/main/examples/spikesortingview_example.py

## Live example

[Tetrode example 1 - spikesortingview](https://www.figurl.org/f?v=gs://figurl/spikesortingview-1&d=79f878acca63c2527d2e5d99189852047b5af2c2&channel=flatiron1&label=despereaux20191125_.nwb_02_r1_13_franklab_default_hippocampus)