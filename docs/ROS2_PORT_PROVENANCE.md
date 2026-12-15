# ROS2 MID-360 candidate
Parent (stage4 ROS1 baseline): 636814fecfb83b739b014a22812f7f60dd6496e8
ROS2 donor: JohnLennon-dw/S10-Ultra_mapping@f84838cab21d202e6c36a72002ca696b25423472

This branch imports the existing S10 ROS2 source, including mapper, IMU, voxel, visual and diagnostic files, as an isolated candidate. It does NOT claim numerical equivalence to the parent. The donor includes mathematical and runtime differences (guarded map insertion, reliability/freeze logic, IMU time repair, queue management and iteration behavior), beyond ROS migration. LIO configs disable additional state gating and occlusion threshold controls; remaining differences require audit and tests. MID-360 uses dedicated type 101/102 paths, not S10 ROI normalization. Candidate configs are examples, not verified copies of F03/F04/F05 effective configurations. Driving calibration is nominal.

Build in an isolated Humble workspace using the existing verified ROS2 vikit and Livox driver. See docs/MID360_ROS2_PORT.md. Test three datasets against frozen ROS1 effective configs, inputs, timestamps and intermediate traces. Verify retained versus raw scan endpoint, IMU windows, initialization, deskew, residuals, state/covariance, map and publish epoch. Do not align/tune to conceal differences. Visual mode is not validated. No compilation or replay has been executed by the remote editing session.
