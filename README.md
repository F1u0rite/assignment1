# AAE5303 Environment Setup Report 


---

## 1. System Information

**Computer model:**  
_Macbook Pro M4 Pro & Desktop_

**CPU / RAM:**  
_Macbook: M4 Pro 24G RAM; Desktop: INTEL i5-12400f 16G RAM_

**Host OS:**  
_Macbook: macOS Sequoia; Desktop: Windows 11_

**Linux/ROS environment type:**  
_Ubuntu in VM (VMware)_

---

## 2. Python Environment Check

### 2.1 Steps Taken

**Tool used:**  
_conda_

**Key commands you ran:**
```bash
conda -n aae5303 python=3.10.19
conda activate aae5303
pip install -r requirements.txt
```

**Any deviations from the default instructions:**  
_Installed catkin-pkg in the conda environment (via pip) to satisfy ROS-related Python dependency._

### 2.2 Test Results


```bash
python scripts/test_python_env.py
```

**Output:**
```bash
(aae5303) fluorite@fluorite:~/AAE5303/assignment1$ python scripts/test_python_env.py
========================================
AAE5303 Environment Check (Python + ROS)
Goal: help you verify your environment and understand what each check means.
========================================

Step 1: Environment snapshot
  Why: We capture platform/Python/ROS variables to diagnose common setup mistakes (especially mixed ROS env).
Step 2: Python version
  Why: The course assumes Python 3.10+; older versions often break package wheels.
Step 3: Python imports (required/optional)
  Why: Imports verify packages are installed and compatible with your Python version.
Step 4: NumPy sanity checks
  Why: We run a small linear algebra operation so success means more than just `import numpy`.
Step 5: SciPy sanity checks
  Why: We run a small FFT to confirm SciPy is functional (not just installed).
Step 6: Matplotlib backend check
  Why: We generate a tiny plot image (headless) to confirm plotting works on your system.
Step 7: OpenCV PNG decoding (subprocess)
  Why: PNG decoding uses native code; we isolate it so corruption/codec issues cannot crash the whole report.
Step 8: Open3D basic geometry + I/O (subprocess)
  Why: Open3D is a native extension; ABI mismatches can segfault. Subprocess isolation turns crashes into readable failures.
Step 9: ROS toolchain checks
  Why: The course requires ROS tooling. This check passes if ROS 2 OR ROS 1 is available (either one is acceptable).
  Action: building ROS 2 workspace package `env_check_pkg` (this may take 1-3 minutes on first run)...
  Action: running ROS 2 talker/listener for a few seconds to verify messages flow...
Step 10: Basic CLI availability
  Why: We confirm core commands exist on PATH so students can run the same commands as in the labs.

=== Summary ===
✅ Environment: {
  "platform": "Linux-5.15.0-164-generic-aarch64-with-glibc2.35",
  "python": "3.10.19",
  "executable": "/home/fluorite/miniforge3/envs/aae5303/bin/python",
  "cwd": "/home/fluorite/AAE5303/assignment1",
  "ros": {
    "ROS_VERSION": "2",
    "ROS_DISTRO": "humble",
    "ROS_ROOT": null,
    "ROS_PACKAGE_PATH": null,
    "AMENT_PREFIX_PATH": "/opt/ros/humble",
    "CMAKE_PREFIX_PATH": null
  }
}
✅ Python version OK: 3.10.19
✅ Module 'numpy' found (v2.2.6).
✅ Module 'scipy' found (v1.13.1).
✅ Module 'matplotlib' found (v3.8.4).
✅ Module 'cv2' found (v4.10.0).
✅ Module 'rclpy' found (vunknown).
✅ numpy matrix multiply OK.
✅ numpy version 2.2.6 detected.
✅ scipy FFT OK.
✅ scipy version 1.13.1 detected.
✅ matplotlib backend OK (Agg), version 3.8.4.
✅ OpenCV OK (v4.10.0), decoded sample image 128x128.
✅ Open3D OK (v0.19.0+80a41cd), NumPy 2.2.6.
✅ Open3D loaded sample PCD with 8 pts and completed round-trip I/O.
✅ ROS 2 CLI OK: /opt/ros/humble/bin/ros2
✅ ROS 1 tools not found (acceptable if ROS 2 is installed).
✅ colcon found: /usr/bin/colcon
✅ ROS 2 workspace build OK (env_check_pkg).
✅ ROS 2 runtime OK: talker and listener exchanged messages.
✅ Binary 'python3' found at /home/fluorite/miniforge3/envs/aae5303/bin/python3

All checks passed. You are ready for AAE5303 🚀
```

```bash
python scripts/test_open3d_pointcloud.py
```

**Output:**
```bash
(aae5303) fluorite@fluorite:~/AAE5303/assignment1$ python scripts/test_open3d_pointcloud.py
ℹ️ Loading /home/fluorite/AAE5303/assignment1/data/sample_pointcloud.pcd ...
✅ Loaded 8 points.
   • Centroid: [0.025 0.025 0.025]
   • Axis-aligned bounds: min=[0. 0. 0.], max=[0.05 0.05 0.05]
✅ Filtered point cloud kept 7 points.
✅ Wrote filtered copy with 7 points to /home/fluorite/AAE5303/assignment1/data/sample_pointcloud_copy.pcd
   • AABB extents: [0.05 0.05 0.05]
   • OBB  extents: [0.08164966 0.07071068 0.05773503], max dim 0.0816 m
🎉 Open3D point cloud pipeline looks good.
```

**Screenshot:**  

![Python Tests Passing](~/fluorite/Pictures/Screenshots/assignment1-1.png)

---

## 3. ROS 2 Workspace Check

### 3.1 Build the workspace

Paste the build output summary (final lines only):

A generic shell function was added to .bashrc to activate different ROS 2 workspaces by sourcing the corresponding install/setup.bash.

```bash
use_rosws_5303 () {
  local ws="$1"
  if [ -z "$ws" ]; then
    echo "Usage: use_rosws /abs/path/to/ws"
    return 1
  fi
  if [ ! -f "$ws/install/setup.bash" ]; then
    echo "[ERR] not found: $ws/install/setup.bash (did you colcon build?)"
    return 1
  fi

  conda activate aae5303
  source /opt/ros/humble/setup.bash
  source "$ws/install/setup.bash"

  echo "[OK] ROS2 humble + conda($CONDA_DEFAULT_ENV) + ws=$ws"
}
```

```bash
use_rosws_5303 ~/AAE5303/assignment1/ros2_ws
cd ~/AAE5303/assignment1/ros2_ws
colcon build
```

**Expected output:**
```
Summary: 1 package finished [x.xx s]
```

**Your actual output:**
```bash
(aae5303) fluorite@fluorite:~/AAE5303/assignment1/ros2_ws$ colcon build
Starting >>> env_check_pkg
Finished <<< env_check_pkg [0.04s]

Summary: 1 package finished [0.13s]
```

### 3.2 Run talker and listener

Show both source commands:

```bash
use_rosws_5303 ~/AAE5303/assignment1/ros2_ws
cd ~/AAE5303/assignment1/ros2_ws
```

**Then run talker:**
```bash
ros2 run env_check_pkg talker
```

**Output (3–4 lines):**
```bash
[INFO] [1769328603.867196002] [env_check_pkg_talker]: Publishing: 'AAE5303 hello #10'
[INFO] [1769328604.366108960] [env_check_pkg_talker]: Publishing: 'AAE5303 hello #11'
[INFO] [1769328604.862267211] [env_check_pkg_talker]: Publishing: 'AAE5303 hello #12'

```

**Run listener:**
```bash
ros2 run env_check_pkg listener
```

**Output (3–4 lines):**
```bash
[INFO] [1769328695.363415170] [env_check_pkg_listener]: I heard: 'AAE5303 hello #193'
[INFO] [1769328695.863369337] [env_check_pkg_listener]: I heard: 'AAE5303 hello #194'
[INFO] [1769328696.362940171] [env_check_pkg_listener]: I heard: 'AAE5303 hello #195'
[INFO] [1769328696.863126296] [env_check_pkg_listener]: I heard: 'AAE5303 hello #196'
```

**Alternative (using launch file):**
```bash
ros2 launch env_check_pkg env_check.launch.py
```

**Screenshot:**  
_[Include one screenshot showing talker + listener running]_

![Talker and Listener Running](path/to/your/screenshot.png)

---

## 4. Problems Encountered and How I Solved Them

> **Note:** Write 2–3 issues, even if small. This section is crucial — it demonstrates understanding and problem-solving.

### Issue 1: [Write the exact error message or problem]

**Cause / diagnosis:**  
_[Explain what you think caused it]_

**Fix:**  
_[The exact command/config change you used to solve it]_

```bash
[Your fix command/code here]
```

**Reference:**  
_[Official ROS docs? StackOverflow? AI assistant? Something else?]_

---

### Issue 2: [Another real error or roadblock]

**Cause / diagnosis:**  
_[Explain what you think caused it]_

**Fix:**  
_[The exact command/config change you used to solve it]_

```bash
[Your fix command/code here]
```

**Reference:**  
_[Official ROS docs? StackOverflow? AI assistant? Something else?]_

---

### Issue 3 (Optional): [Title]

**Cause / diagnosis:**  
_[Explain what you think caused it]_

**Fix:**  
_[The exact command/config change you used to solve it]_

```bash
[Your fix command/code here]
```

**Reference:**  
_[Official ROS docs? StackOverflow? AI assistant? Something else?]_

---

## 5. Use of Generative AI (Required)

Choose one of the issues above and document how you used AI to solve it.

> **Goal:** Show critical use of AI, not blind copying.

### 5.1 Exact prompt you asked

**Your prompt:**
```
[Copy-paste your actual message to the AI, not a summary]
```

### 5.2 Key helpful part of the AI's answer

**AI's response (relevant part only):**
```
[Quote only the relevant part of the AI's answer]
```

### 5.3 What you changed or ignored and why

Explain briefly:
- Did the AI recommend something unsafe?
- Did you modify its solution?
- Did you double-check with official docs?

**Your explanation:**  
_[Write your analysis here]_

### 5.4 Final solution you applied

Show the exact command or file edit that fixed the problem:

```bash
[Your final command/code here]
```

**Why this worked:**  
_[Brief explanation]_

---

## 6. Reflection (3–5 sentences)

Short but thoughtful:

- What did you learn about configuring robotics environments?
- What surprised you?
- What would you do differently next time (backup, partitioning, reading error logs, asking better AI questions)?
- How confident do you feel about debugging ROS/Python issues now?

**Your reflection:**

_[Write your 3-5 sentence reflection here]_

---

## 7. Declaration

✅ **I confirm that I performed this setup myself and all screenshots/logs reflect my own environment.**

**Name:**  
_[Your name]_

**Student ID:**  
_[Your student ID]_

**Date:**  
_[Date of submission]_

---

## Submission Checklist

Before submitting, ensure you have:

- [ ] Filled in all system information
- [ ] Included actual terminal outputs (not just screenshots)
- [ ] Provided at least 2 screenshots (Python tests + ROS talker/listener)
- [ ] Documented 2–3 real problems with solutions
- [ ] Completed the AI usage section with exact prompts
- [ ] Written a thoughtful reflection (3–5 sentences)
- [ ] Signed the declaration

---

**End of Report**
