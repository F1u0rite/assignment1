# AAE5303 Environment Setup Report 


---

## 1. System Information

**Computer model:**  
Macbook Pro M4 Pro & Desktop

**CPU / RAM:**  
Macbook: M4 Pro 24G RAM; Desktop: INTEL i5-12400f 16G RAM

**Host OS:**  
Macbook: macOS Sequoia; Desktop: Windows 11

**Linux/ROS environment type:**  
Ubuntu in VM (Parallels(Mac); VMware(Win))

---

## 2. Python Environment Check

### 2.1 Steps Taken

**Tool used:**  
conda

**Key commands you ran:**
```bash
conda -n aae5303 python=3.10.19
conda activate aae5303
pip install -r requirements.txt
```

**Any deviations from the default instructions:**  
Installed catkin_pkg in the conda environment (via pip) to satisfy ROS-related Python dependency.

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

![Python Tests Passing](screenshot/assignment1-1.png)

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
cd ~/AAE5303/assignment1/ros2_ws
conda activate aae5303
source /opt/ros/humble/setup.bash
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

![Talker and Listener Running](screenshot/assignment1-2.png)

---

## 4. Problems Encountered and How I Solved Them

### Issue 1: On ARM64 machines, Open3D version 0.19 is not available in the venv environment.

**Cause / diagnosis:**  
Because precompiled wheels for this architecture are not provided. As a result, the installation fails or only older versions are available.

**Fix:**  
To work around this, I switched to a conda environment because it provides better support for ARM64 and offers prebuilt packages through conda channels.

```bash
cd ~
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh
bash Miniconda3-latest-Linux-aarch64.sh
source ~/.bashrc
```

```bash
cd ~
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
source ~/.bashrc
```


**Reference:**  
I pasted the error message from the terminal into ChatGPT, which then suggest a solution for installing the conda environment instead of using venv environment.

### Issue 2: In the conda environment, colcon build cannot build successfully.

**Cause / diagnosis:**  
Missing the catkin_pkg package.

**Fix:**  

```bash
conda install -c conda-forge catkin_pkg -y
```

**Reference:**  
I pasted the error message from the terminal into ChatGPT, which then provided a solution for installing the missing package in the conda environment.

---

## 5. Use of Generative AI (Required)

Choose one of the issues above and document how you used AI to solve it.

> **Goal:** Show critical use of AI, not blind copying.

### 5.1 Exact prompt you asked

**Your prompt:**
```
(lae-o3d19) fluorite@fluorite:~/PolyU-AAE5303-env-smork-test$ cd ~/PolyU-AAE5303-env-smork-test/ros2_ws
colcon build --event-handlers console_direct+ --executor sequential
Starting >>> env_check_pkg
-- Found ament_cmake: 1.3.12 (/opt/ros/humble/share/ament_cmake/cmake)
-- Found rclcpp: 16.0.17 (/opt/ros/humble/share/rclcpp/cmake)
-- Found rosidl_generator_c: 3.1.8 (/opt/ros/humble/share/rosidl_generator_c/cmake)
-- Found rosidl_adapter: 3.1.8 (/opt/ros/humble/share/rosidl_adapter/cmake)
-- Found rosidl_generator_cpp: 3.1.8 (/opt/ros/humble/share/rosidl_generator_cpp/cmake)
-- Using all available rosidl_typesupport_c: rosidl_typesupport_fastrtps_c;rosidl_typesupport_introspection_c
-- Using all available rosidl_typesupport_cpp: rosidl_typesupport_fastrtps_cpp;rosidl_typesupport_introspection_cpp
-- Found rmw_implementation_cmake: 6.1.2 (/opt/ros/humble/share/rmw_implementation_cmake/cmake)
-- Found rmw_fastrtps_cpp: 6.2.9 (/opt/ros/humble/share/rmw_fastrtps_cpp/cmake)
-- Using RMW implementation 'rmw_fastrtps_cpp' as default
-- Found ament_lint_auto: 0.12.14 (/opt/ros/humble/share/ament_lint_auto/cmake)
Traceback (most recent call last):
  File "/opt/ros/humble/share/ament_cmake_core/cmake/core/package_xml_2_cmake.py", line 22, in <module>
    from catkin_pkg.package import parse_package_string
ModuleNotFoundError: No module named 'catkin_pkg'
CMake Error at /opt/ros/humble/share/ament_cmake_core/cmake/core/ament_package_xml.cmake:95 (message):
  execute_process(/home/fluorite/miniforge3/envs/lae-o3d19/bin/python3
  /opt/ros/humble/share/ament_cmake_core/cmake/core/package_xml_2_cmake.py
  /home/fluorite/PolyU-AAE5303-env-smork-test/ros2_ws/src/env_check_pkg/package.xml
  /home/fluorite/PolyU-AAE5303-env-smork-test/ros2_ws/build/env_check_pkg/ament_cmake_core/package.cmake)
  returned error code 1
Call Stack (most recent call first):
  /opt/ros/humble/share/ament_cmake_core/cmake/core/ament_package_xml.cmake:49 (_ament_package_xml)
  /opt/ros/humble/share/ament_lint_auto/cmake/ament_lint_auto_find_test_dependencies.cmake:31 (ament_package_xml)
  CMakeLists.txt:28 (ament_lint_auto_find_test_dependencies)


-- Configuring incomplete, errors occurred!
See also "/home/fluorite/PolyU-AAE5303-env-smork-test/ros2_ws/build/env_check_pkg/CMakeFiles/CMakeOutput.log".
--- stderr: env_check_pkg
Traceback (most recent call last):
  File "/opt/ros/humble/share/ament_cmake_core/cmake/core/package_xml_2_cmake.py", line 22, in <module>
    from catkin_pkg.package import parse_package_string
ModuleNotFoundError: No module named 'catkin_pkg'
CMake Error at /opt/ros/humble/share/ament_cmake_core/cmake/core/ament_package_xml.cmake:95 (message):
  execute_process(/home/fluorite/miniforge3/envs/lae-o3d19/bin/python3
  /opt/ros/humble/share/ament_cmake_core/cmake/core/package_xml_2_cmake.py
  /home/fluorite/PolyU-AAE5303-env-smork-test/ros2_ws/src/env_check_pkg/package.xml
  /home/fluorite/PolyU-AAE5303-env-smork-test/ros2_ws/build/env_check_pkg/ament_cmake_core/package.cmake)
  returned error code 1
Call Stack (most recent call first):
  /opt/ros/humble/share/ament_cmake_core/cmake/core/ament_package_xml.cmake:49 (_ament_package_xml)
  /opt/ros/humble/share/ament_lint_auto/cmake/ament_lint_auto_find_test_dependencies.cmake:31 (ament_package_xml)
  CMakeLists.txt:28 (ament_lint_auto_find_test_dependencies)


---
Failed   <<< env_check_pkg [0.20s, exited with code 1]

Summary: 0 packages finished [0.29s]
  1 package failed: env_check_pkg
  1 package had stderr output: env_check_pkg
```

### 5.2 Key helpful part of the AI's answer

**AI's response (relevant part only):**
```
报错已经非常明确了，而且好修：

ament_cmake 在执行 package_xml_2_cmake.py 时，用的是你的 conda 环境里的 python3：
/home/fluorite/miniforge3/envs/lae-o3d19/bin/python3
这个 python 里缺少 catkin_pkg，于是：
ModuleNotFoundError: No module named 'catkin_pkg'

所以失败根因不是 ARM/x86，而是 ROS 构建链被 conda 的 Python 截胡了。

✅ 修复方案（我推荐你用方案 A）
方案 A：在 conda 环境里装 catkin_pkg（最简单、最不折腾）

在 (lae-o3d19) 里执行：

conda install -c conda-forge catkin_pkg -y


然后清理并重编：

cd ~/PolyU-AAE5303-env-smork-test/ros2_ws
rm -rf build install log
colcon build --event-handlers console_direct+ --executor sequential


这会让 conda 的 python3 能 import catkin_pkg，ament_cmake 的脚本就能继续跑。
```

### 5.3 What you changed or ignored and why

Explain briefly:
- Did the AI recommend something unsafe?
- Did you modify its solution?
- Did you double-check with official docs?

**Your explanation:**  
The AI correctly identified that the build failure was caused by a missing catkin_pkg module in the active conda environment. I chose to install catkin_pkg via conda-forge (Option A), as it safely resolved the issue without changing the environment structure. The solution was consistent with ROS 2 build requirements and was verified by a successful colcon build. No unsafe recommendations were made.

### 5.4 Final solution you applied

Show the exact command or file edit that fixed the problem:

```bash
conda install -c conda-forge catkin_pkg -y
```

**Why this worked:**  
This worked because the ROS 2 build system invoked the Python interpreter from the active conda environment, and installing catkin_pkg into that environment ensured the required module was available when ament_cmake parsed the package.xml file.

---

## 6. Reflection (3–5 sentences)

Short but thoughtful:

- What did you learn about configuring robotics environments?
- What surprised you?
- What would you do differently next time (backup, partitioning, reading error logs, asking better AI questions)?
- How confident do you feel about debugging ROS/Python issues now?

**Your reflection:**

Through this Ubuntu 22.04 environment setup, I learned that ROS, Python virtual environments, and system-level dependencies are tightly coupled, so isolation and version matching are critical. What surprised me was that issues like missing catkin_pkg/ament_package or unavailable Open3D builds were often not coding mistakes, but caused by architecture constraints and differences between installation channels. Next time I will make backups first, read error logs more carefully, and verify AI suggestions against official documentation before applying changes. After repeatedly troubleshooting build and dependency errors, I feel much more confident debugging ROS/Python issues and I now approach problems with a more systematic workflow.

---

## 7. Declaration

✅ **I confirm that I performed this setup myself and all screenshots/logs reflect my own environment.**

**Name:**  
SUN Jiaming

**Student ID:**  
25043507G

**Date:**  
1/26/2026

---

## Submission Checklist

Before submitting, ensure you have:

- [✅] Filled in all system information
- [✅] Included actual terminal outputs (not just screenshots)
- [✅] Provided at least 2 screenshots (Python tests + ROS talker/listener)
- [✅] Documented 2–3 real problems with solutions
- [✅] Completed the AI usage section with exact prompts
- [✅] Written a thoughtful reflection (3–5 sentences)
- [✅] Signed the declaration

---

**End of Report**
