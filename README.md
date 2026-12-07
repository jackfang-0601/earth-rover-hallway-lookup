# Earth Rover hallway lookup

This project tests whether Earth Rover can recognize a hallway entrance on a return trip. MegaLoc retrieves candidate frames, SuperPoint detects local features, and LightGlue matches them. The code runs offline on recorded front-camera images.

## Results

For one target image, MegaLoc placed the ORB baseline’s best frame in its top five on **all four runs**. Geometric verification accepted two matches and returned **unknown** on the other two.

| Full run | ORB best frame | MegaLoc rank of that frame | Geometric inliers / local matches at that frame | Final lookup |
| --- | ---: | ---: | ---: | --- |
| 1 | 600 | 1 | 105 / 341 (30.8%) | Frame 600 |
| 2 | 520 | 4 | 32 / 115 (27.8%) | Unknown |
| 3 | 510 | 1 | 53 / 266 (19.9%) | Unknown |
| 4 | 530 | 1 | 207 / 438 (47.3%) | Frame 530 |

The query was [frame 289 from short run 1](query.jpg). We searched every tenth front-camera frame across four full runs (789 reference frames total) and verified the top five per run. Acceptance required at least 20 RANSAC inliers and a 30% inlier ratio. In runs 2 and 3, every candidate fell below the ratio threshold. These four runs cover a single doorway. Accuracy across different locations and the false-accept rate still need independent labels.

[Download the scores for all 20 candidates](candidates.csv).

## Reproduce the lookup

[Download and extract the code and setup guide](rover-lookup.zip). From the extracted folder, run the following with Python 3.12, Git, and curl installed. Supply your target image and a directory of SDK HDF5 recordings.

```sh
sh setup_place_lookup.sh
work/place-env/bin/python megaloc_target_lookup.py \
  --target-image hallway.jpg --search-dir recordings/
```

## Contribute a test

Choose a target and a separate recording. Before running the lookup, label the expected frame range or mark the target absent. Similar-looking doorways are especially helpful for measuring false accepts. Use the default settings for the first comparison.

[Report your result in a GitHub issue](https://github.com/jackfang-0601/earth-rover-hallway-lookup/issues/new?title=Hallway+lookup+test). Include the target and run, expected frame range, selected frame or “unknown,” and relevant rows from the candidate CSV. If you change the thresholds, include the values.
