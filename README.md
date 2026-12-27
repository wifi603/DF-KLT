# DF-KLT

Deformation-field KLT (DF-KLT) tracks sparse features from one image to the next. It takes the place of the
Kanade–Lucas–Tomasi (KLT) call in the front end of a visual-inertial odometry system.

KLT matches a patch by translation only. When the camera rolls or moves along its optical axis, the patch rotates or
changes scale, and the endpoint of the track acquires a systematic error that the forward–backward (FB) check does not
reveal. DF-KLT takes the deformation of each patch from the neighboring tracks and solves for the endpoint again:

1. All features are tracked with pyramidal KLT forward and backward. Tracks with a small FB error are reliable.
2. The other features are tracked again from positions predicted by the local flow field and by a homography.
3. A local affine flow field is fitted to the reliable tracks around each feature. Its gradient deforms the patch, and
   the endpoint is solved for again together with a gain and an offset.
4. The field is fitted to the corrected tracks, and the endpoints are corrected a second time.

The tracker needs only the two images and the feature positions. It uses no inertial data, camera calibration, depth or
training data.

The method is described in

> F. Yin and H. Qiu, "DF-KLT: KLT Feature Tracking with a Local Deformation Field for Visual-Inertial Odometry,"
> manuscript, 2026.

## Status

This repository does not contain the source code yet. The tracker is a C++17 library that depends only on OpenCV 4, and
its output has the form of `cv::calcOpticalFlowPyrLK`, so that only the tracking call of an existing front end changes.

## Limits

- The flow around a feature must be close to affine. Where the depth changes strongly between neighboring features, the
  field is inaccurate.
- In the paper, stereo odometry on the driving sequences of KITTI did not improve significantly, and it failed on a
  highway sequence.
- A feature needs at least six reliable tracks for a field, and ten others if its own track is reliable. Otherwise it
  keeps its KLT endpoint.
- An endpoint that KLT places more than 1 px from the solution is not corrected. This happens under strong
  changes of brightness, because KLT itself does not model them.
- Where patches hardly deform, the correction of the deformation brings no measurable gain in the trajectory.

## License

The code will be released under the [BSD 3-Clause License](LICENSE).
