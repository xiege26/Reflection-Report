# AAE5303 Robust Control Technology Post-Lesson Reflection Report

**Student Name:** [WANG Xiaohan] 
**Student ID:** [25047428g]  
**Group Number:** [Fan Shiyu, Xiong Haoran]  
**Date:** [2026/4/22]

---

## Section 1: AI Usage Experience

During the AAE5303 project on ORB-SLAM3 Monocular Visual Odometry for the MARS-LVIG AMtown02 dataset, I used Cursor extensively as my primary development tool.

**Tasks AI Assisted With:**

- **Configuration file understanding** — I asked Cursor to explain ORB-SLAM3 YAML parameters like Camera.bf (baseline), ThDepth (depth threshold), and sensor calibration fields. This helped me understand why the YAML specified 1224×1024 resolution when the raw bag images were 2448×2048.
- **Code modification** — Cursor helped me add 0.5x image downsampling in ros_mono_compressed.cc. I described the JPEG decode pipeline and asked for the correct OpenCV resize syntax with interpolation flags.
- **Error diagnosis** — When CameraTrajectory.txt contained 0 poses, I asked Cursor to review the topic remapping logic. It correctly identified that I was accidentally remapping `/dji_osdk_ros/imu` to `/imu` when the code subscribed to the original topic name.
- **Evaluation pipeline** — I used Cursor to construct the `evo_ape` and `evo_rpe` commands with proper flags (`--align`, `--correct_scale`, `--t_max_diff 0.1`).

**Frequency:** I used Cursor nearly every coding session during Weeks 3–10, averaging 1–2 hours per day of active development.

**Most Useful Features:**
- Chat for configuration debugging and understanding SLAM concepts
- Inline code completion for ROS launch files and Dockerfile mount paths
- Code references to jump between ros_mono_compressed.cc and ORB-SLAM3 core source files

---

## Section 2: Understanding AI Limitations

### What Went Wrong

When configuring the camera intrinsic parameters for the AMtown02 dataset, I asked Cursor to help me verify the YAML configuration. The AI suggested that the camera resolution should match the raw bag images at 2448×2048, citing ORB-SLAM3's "standard" resolution handling.

However, this was misleading — the YAML file I had (AMtown_Mono(1).yaml) already specified `Camera.width: 1224` and `Camera.height: 1024` (half resolution). The actual bag images were indeed 2448×2048, and the YAML comment indicated downsampling was handled in ros_mono_compressed.cc.

### Why It Happened

Cursor did not have access to the specific dataset documentation or the code modification history. It assumed ORB-SLAM3 processed images at their native resolution, unaware that a custom 0.5x downsampling step was part of the workflow.

### How I Detected the Issue

I noticed the discrepancy when reading the YAML file carefully:
- YAML declares: `Camera.width: 1224`, `Camera.height: 1024`
- Bag images are: 2448×2048 (confirmed via `rosbag info`)
- The code comment stated: "Downsampled 0.5x in ros_mono_compressed.cc"

This was a documentation-code mismatch — the YAML comment promised downsampling code that did not yet exist.

### How I Fixed It

I added the downsampling code to ros_mono_compressed.cc:

```cpp
cv::Mat image = cv::imdecode(cv::Mat(msg->data), cv::IMREAD_COLOR);
if(image.empty()) {
    ROS_ERROR("Failed to decode compressed image");
    return;
}
cv::Mat imageHalf;
cv::resize(image, imageHalf, cv::Size(), 0.5, 0.5, cv::INTER_LINEAR);
image = imageHalf;
```

This resolved the intrinsic mismatch and improved tracking quality.

---

## Section 3: Engineering Validation

To ensure AI-generated solutions were reliable, I validated them through multiple approaches:

### 1. Cross-referencing documentation

For the image downsampling fix, I verified:
- `rosbag info` confirmed raw image resolution
- ORB-SLAM3 YAML schema required matching width/height
- OpenCV `cv::resize` with `INTER_LINEAR` was appropriate for 0.5x downsampling

### 2. Quantitative evaluation with evo tools

After fixing the resolution mismatch, I ran trajectory evaluation against RTK ground truth:

```bash
evo_ape tum AMtown02_groundtruth.txt CameraTrajectory.txt --align --correct_scale --t_max_diff 0.1 -va
```

This gave ATE RMSE of 181.49m for pure monocular mode. I validated this result was reproducible by running the same bag twice.

### 3. Comparing baselines

I compared monocular results against the Mono-Inertial baseline to contextualize errors. The scale correction factor (7.700) confirmed the monocular scale ambiguity issue — this was expected behavior, not a bug.

---

## Section 4: Problem-Solving Process

### Major Challenge: CameraTrajectory.txt Contains 0 Poses

After playing the ROS bag, CameraTrajectory.txt was empty — 0 poses recorded.

**Diagnosis Steps:**

1. **Check if ORB-SLAM3 initialized** — The terminal showed "Initialization of Atlas from scratch" but no frame tracking messages.
2. **Inspect bag topics** — `rosbag info AMtown02.bag` showed `/left_camera/image/compressed` and `/dji_osdk_ros/imu`.
3. **Inspect subscriber code** — In ros_mono_compressed.cc, the node subscribed to `/camera/image_raw/compressed`. I had used a topic remap:

   ```bash
   rosbag play ... /left_camera/image/compressed:=/camera/image_raw/compressed /dji_osdk_ros/imu:=/imu  ← WRONG
   ```

4. **Identify root cause** — The inertial node (ros_mono_inertial_compressed.cc) subscribes to `/dji_osdk_ros/imu`, NOT `/imu`. My accidental remap broke IMU synchronization.

**Resolution:**

Removed the IMU remap entirely:

```bash
rosbag play ... /left_camera/image/compressed:=/camera/image_raw/compressed
```

CameraTrajectory.txt then recorded 5102 poses (vs. 7500 ground truth points, 70.03% completeness).

**AI Help vs. Self-Reasoning:**

Cursor correctly identified that topic remapping was the likely culprit for missing poses. However, finding the specific buggy line (`/dji_osdk_ros/imu:=/imu`) required reading the source code myself — Cursor could not see the actual subscription code.

---

## Section 5: Learning Growth

### Skills Improved

- **ROS debugging** — I learned to inspect bag topics, use `rosnode list`, `rostopic echo`, and understand the remapping syntax (`A:=B` means "publish A as B").
- **ORB-SLAM3 internals** — I now understand Atlas initialization, tracking threads, and how camera resolution affects feature extraction.
- **Trajectory evaluation** — I learned to use `evo_ape` (ATE) and `evo_rpe` (drift) metrics with Sim(3) alignment and scale correction.
- **Docker and ROS workspace setup** — Configuring the ORB-SLAM3 Docker image from scratch taught me about Eigen3, Pangolin, and OpenCV dependencies.

### Confidence Growth

At the start, ROS topic remapping felt like magic syntax. Now I understand the publisher-subscriber graph and can debug disconnected nodes. The project's 181m ATE error initially looked catastrophic, but after comparing with the Mono-Inertial baseline (88m), I understood this was expected monocular scale ambiguity — not a coding failure.

---

## Section 6: Critical Reflection

### AI's Role — Double-Edged Sword

Cursor accelerated boilerplate tasks (Dockerfiles, launch files, evaluation commands) and helped me decode ORB-SLAM3 YAML parameters. However, it also created overconfidence — I accepted its suggestion to use full-resolution images without checking the YAML comment that promised downsampling.

### Over-reliance Detected

During the topic remapping bug, I spent 2 hours asking Cursor for solutions before finally reading the source code myself. Cursor kept suggesting "check your camera calibration" when the real issue was topic graph disconnection.

### What I Would Do Differently

- Read source code first, ask AI second — for bugs, the code is the ground truth.
- Implement at least one core SLAM component (e.g., ORB feature extraction) from scratch to deepen understanding.
- Keep a personal debug log of real vs. AI-suggested fixes to build intuition for when AI is likely wrong.

---

## Section 7: Evidence

### 7.1 Code Snippet — Downsampling Fix

```cpp
// BEFORE (missing downsampling):
cv::Mat image = cv::imdecode(cv::Mat(msg->data), cv::IMREAD_COLOR);

// AFTER (correct 0.5x downsampling):
cv::Mat image = cv::imdecode(cv::Mat(msg->data), cv::IMREAD_COLOR);
cv::Mat imageHalf;
cv::resize(image, imageHalf, cv::Size(), 0.5, 0.5, cv::INTER_LINEAR);
image = imageHalf;
```

### 7.2 Evaluation Results

| Metric | Value |
|--------|-------|
| Scale correction | 7.700 |
| ATE RMSE | 181.49 m |
| Completeness | 70.03% (3571/5102 matched) |
| RPE Trans Drift | 2.899 m/m |
| RPE Rot Drift | 110.8 deg/100m |

### 7.3 Prompt Example — AI Misleading

> **Me:** "Why is CameraTrajectory.txt empty after running ORB-SLAM3?"
>
> **Cursor:** "Check your camera intrinsic parameters and ensure the resolution in YAML matches the bag images."

→ This was unhelpful. The real issue was topic remapping, not camera intrinsics. I had to find the bug by reading ros_mono_inertial_compressed.cc myself.
```
