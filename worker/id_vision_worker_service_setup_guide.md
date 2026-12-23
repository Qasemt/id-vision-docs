# 📘 ID Vision Worker Service Installation & Management Guide

This document provides step-by-step instructions for installing, configuring, and managing the **ID Vision Worker** service on Windows systems using the `install_id_vision_worker_service.bat` script.

---

## ⚙️ Prerequisites

Before running the installation script, make sure all the following components are installed properly.

### 🐍 Python

- **Version:** Python **3.12.5** or later
- **Download:** [Python 3.12.5 (Windows x64)](https://www.python.org/ftp/python/3.12.5/python-3.12.5-amd64.exe)
- During installation, **check the box**:

  > ✅ “Add Python to PATH”

#### Verify installation

```bash
python --version
# Expected output: Python 3.12.5

pip --version
# Example output: pip 23.0.1
```

---

### 🧱 Microsoft Visual C++ Redistributable

Required to avoid DLL errors when running compiled modules (e.g., ffmpeg or numpy).

- **Download link:** [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe)
- Install and reboot your system if prompted.

---

### 🎞️ FFmpeg (for video processing)

1. Download **FFmpeg** Windows build from:
   [FFmpeg Official Builds](https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.7z)

2. Extract the archive to a folder, e.g.:

   ```
   C:\work_space\tools\ffmpeg
   ```

3. Add the FFmpeg `bin` folder to your **Windows PATH**:

   - Right-click **This PC → Properties**
   - Go to **Advanced system settings**
   - Click **Environment Variables**
   - Under “System variables”, select `Path` → **Edit**
   - Add:

     ```
     C:\work_space\tools\ffmpeg
     ```

---

### 🔧 NSSM (Non-Sucking Service Manager)

NSSM is used to install Python scripts as Windows services.

- **Download:** [NSSM Official Site](https://nssm.cc/download)
- **Recommended path:**

  ```
  C:\work_space\tools\nssm\nssm.exe
  ```

---

## 📂 Project Folder Setup

Create a workspace folder and copy the necessary files:

```bash
C:\work_space\id_vision_worker\
```

Place the following files in this folder:

| File / Folder                              | Description                                                    |
| ------------------------------------------ | -------------------------------------------------------------- |
| `install_id_vision_worker_service.bat`     | Main installation and service management script                |
| `id_vision_worker-0.0.26-py3-none-any.whl` | Offline package wheel file                                     |
| `wheelhouse\`                              | Folder containing dependency wheels (e.g., `numpy` and others) |
| `run_id_vision_worker.bat`                 | The service runner script                                      |

> ⚠️ **Note:** The `.whl` file and `wheelhouse` folder **must** be in the same directory as the script.

Example structure:

```
C:\work_space\id_vision_worker\
│
├── install_id_vision_worker_service.bat
├── run_id_vision_worker.bat
├── id_vision_worker-0.0.26-py3-none-any.whl
└── wheelhouse\
     └── numpy-1.26.0-cp312-cp312-win_amd64.whl
```

---

## 🚀 Running the Installer Script

1. **Right-click** `install_id_vision_worker_service.bat`
2. Choose **Run as Administrator**

The script will:

- Check admin privileges
- Ask for paths (working directory, NSSM, FFmpeg, etc.)
- Validate the environment
- Create a Python virtual environment
- Install dependencies (offline or online)
- Offer a service management menu

---

## 🧩 Offline Installation (Recommended)

When prompted:

```
Please choose the installation method:
[1] Offline install (from project directory)
[2] Online install (from PyPI)
```

Choose option **1** for offline installation.

Make sure your folder includes:

- `id_vision_worker-0.0.26-py3-none-any.whl`
- `wheelhouse\numpy*.whl`

---

## ⚙️ Service Management Menu

After setup, you’ll see the following menu:

```
===================================================
Service Management Menu
===================================================
[1] Install Service
[2] Remove Service
[3] Start Service
[4] Stop Service
[5] Restart Service
[6] Check Service Status
[7] Uninstall id_vision_worker Package
[8] Exit
---------------------------------------------------
Choose an option:
```

### 🔹 Common Tasks

| Option | Description                              |
| -----: | ---------------------------------------- |
|  **1** | Install service using NSSM               |
|  **3** | Start service                            |
|  **4** | Stop service                             |
|  **5** | Restart service                          |
|  **6** | Check current service status             |
|  **7** | Uninstall the `id_vision_worker` package |
|  **2** | Completely remove the service            |

---

## 🔐 License Activation & Maintenance Mode

**ID Vision Worker** requires a signed, hardware-bound license before it will run its camera capture / face-detection pipeline. The license is tied to the specific machine it is issued for.

### 🧩 How It Works

- On startup, the worker validates `files\license\license.json` against the packaged public key and this machine's hardware fingerprint.
- If the license is **missing, invalid, or expired**, the worker starts in **Maintenance Mode**:
  - The camera capture / face-detection pipeline does **not** start.
  - The admin web UI and hub connectivity (`/api/*`) stay available, so the worker can be diagnosed and licensed without shell access to the device.
  - Every other page is redirected to `/maintenance/`.
- A license issued for **ID Vision Hub** will **not** activate a worker (and vice versa) — each product checks a `product` field in the license file, even though both are signed with the same key.

### 🚀 Activating a License

1. Open the worker's admin UI: `http://<worker-host>:<port>/maintenance/` (default port **8001** — <!-- TODO: confirm --> if changed during installation).
2. Copy the **hardware fingerprint** shown on the page.
3. Send the fingerprint to whoever issues licenses and obtain a `license.json` signed for **this** fingerprint with `"product": "id_vision_worker"`.
4. On the `/maintenance/` page, upload the `.json` file (10 MB max).
5. On success, the worker exits maintenance mode. **Restart the `id_vision_worker` service** (see the **Service Management Menu** section above) so the capture/detection pipeline starts.

### 📂 License File Locations

| File             | Default path (relative to working directory) | Override                          |
| ---------------- | ---------------------------------------------- | ---------------------------------- |
| `license.json`   | `files\license\license.json`                  | `ID_VISION_WORKER_LICENSE_PATH`   |
| `public_key.pem` | `files\license\public_key.pem`                | `ID_VISION_WORKER_PUBLIC_KEY_PATH` |

License levels are `TRIAL`, `BASIC`, `PRO`, `ENTERPRISE`; the worker also enforces the license's `expiration_date`.

### 🎁 Requesting a Free Trial License

While no valid license is active, the `/maintenance/` page offers a free trial request.

1. Make sure the worker machine has internet access.
2. Enter the customer's company or organization name.
3. Click **Request Trial License**.
4. **Restart the `id_vision_worker` service** so the capture/detection pipeline starts.

The trial is issued for **this** machine's fingerprint and lasts **14 days**. Each machine gets **one** trial; a second request is refused. Trials are **not** available on a virtual machine or container — install on physical hardware, or obtain a full license.

### 🖥️ Licenses on a Virtual Machine

On a virtual machine or container, a license works for at most **2 years** from its issue date, even if its own expiry date is later. The license details on the `/maintenance/` page show the earlier of the two dates.

When the 2 years are over, the worker enters Maintenance Mode and the page says so. To keep using the worker, install it on a physical machine or use a hardware key (dongle) license. Physical machines and dongle licenses are not affected by this limit.

### 🤝 Partner-Issued Licenses

A license issued by a partner company from the `/maintenance/` page carries that partner's name. When the partner's branding is built into the worker, the **About** page and the page footer show the partner's name, logo, and copyright. The software version shown is always the worker's real version.

### 🪪 Troubleshooting

| Symptom                                              | Likely Cause                                          | Resolution                                                                                      |
| ----------------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| Redirected to `/maintenance/` on every page           | License missing, invalid, or expired                  | Follow **Activating a License** above                                                            |
| `License validation failed` on upload                 | Wrong fingerprint, wrong `product` field, bad signature | Re-issue the license for the fingerprint shown on `/maintenance/` with `"product": "id_vision_worker"` |
| License uploaded but capture pipeline still not running | Worker left maintenance mode but wasn't restarted    | Restart the `id_vision_worker` service                                                           |
| Maintenance page says the virtual-machine period has ended | The license has run for 2 years on a virtual machine | Install the worker on a physical machine, or use a dongle license                              |
| Trial request refused                                 | A trial was already issued for this machine, the machine is a virtual machine, or there is no internet access | Obtain a full license, or check the internet connection and retry |

---

## ⚙️ Configuring Face Recognition (`/config/face_recognition`)

Face-recognition tuning has its own page in the worker's admin UI, `/config/face_recognition`, separate from the general **Config** page. It edits the `face_recognition:` section of the worker's `config.yaml` through form fields, so you do not hand-edit YAML.

> **Important for installers:** most fields here trade detection accuracy against false positives and false negatives on site. Change one field at a time so you can tell which setting caused a change in behavior. Most changes take effect only after an **application restart**.

### How the page works

The fields are split into five tabs: **Face quality**, **Duplicates**, **Frame gate**, **Rate limit**, and **General**. The page remembers the open tab after you save.

In the first four tabs, each field is a row on the left. Click a row (or its input) to show that field's picture on the right:

- The picture is a row of example cards, each labeled with a value. The labels go from the lowest to the highest value in the field's useful range, for example `0°` to `90°` of head turn.
- The page draws a **green** frame around each card that your current value lets through and a **red** frame around each card it stops. The frames update while you type, before you save.
- **Check Frame Interval** uses **blue** frames instead: they mark the cards inside the interval range, from normal load to high load.
- A yellow note under the picture tells you when a switch (for example **Reject Low-Quality Faces**) turns the check off. All cards then show green.
- Click the picture to open it larger.

**Save Changes** at the bottom of the page saves the fields in every tab at once.

### Detection pipeline (what order things are checked)

`Frame → Frame gate → Face found (face detector) → Face quality → Duplicates → Rate limit → Saved & sent to hub`

### 🙂 Face quality tab

A face that fails one of these checks is skipped, and the camera waits for a better frame.

| Field | Config key | Default | Description |
| ----- | ---------- | ------: | ------------ |
| **Reject Low-Quality Faces** | `reject_low_quality_faces` | `true` | **Master switch for every check in this tab.** OFF: every detected face is used, whatever its angle, size, sharpness, or detection score. |
| Rejection Yaw (°) | `rejection_threshold_yaw` | `32.0` | How far a face may turn left or right and still be used. Picture cards: `0°`–`90°`. |
| Rejection Pitch (°) | `rejection_threshold_pitch` | `15.0` | How far a face may tilt up or down and still be used. Checked only while **Enable Pitch Check** is ON. Picture cards: `40° down`–`40° up`. |
| Enable Pitch Check | `enable_pitch_check` | `true` | Shown under **Rejection Pitch**. OFF: tilt is never checked. **Renamed** from `ignore_pitch_deviation`. Old configs are **not** migrated automatically: after upgrading from a version that saved `ignore_pitch_deviation`, check this switch on the page. |
| Min Eye Ratio | `min_eye_ratio` | `0.32` | Eye distance divided by face width: how front-facing the face is. It is **not** about blinking or closed eyes. Lower values let more turned faces through. Picture cards: `0.10`–`0.45`. |
| Min Detection Score | `min_det_score` | `0.5` | The face detector's confidence (`0`–`1`) that the area really is a face. Catches hair, the back of a head, or face-like shadows. Picture cards: `0.10`–`0.95`. |
| Min Face Area Ratio | `min_face_area_ratio` | `0.01` | Smallest face box as a share of the whole frame (`0.01` = 1%). Faces too far from the camera are skipped. Picture cards: `0.002`–`0.10`. |
| Max Face Area Ratio | `max_face_area_ratio` | `1.0` | Largest face box as a share of the frame. Catches a large shadow or plant misdetected as a face. `1.0` = no limit. Set it per camera after you see a false detection in **Captured Faces** or **Face Tuning**. Picture cards: `0.05`–`1.0`. |
| Min Blur Variance | `min_blur_variance` | `15.0` | Sharpness of the face (higher = sharper). Low-resolution or heavily compressed cameras may need a lower value. Picture cards: `2`–`150`. |

**↺ Reset Quality Thresholds** (under the fields) sets the six thresholds in this tab back to the factory defaults. It does not change the other tabs.

### 🧬 Duplicates tab

A face that matches one seen a moment ago on the same camera is not logged again.

| Field | Config key | Default | Description |
| ----- | ---------- | ------: | ------------ |
| Similarity Threshold | `similarity_threshold` | `0.62` | Two faces closer than this count as the same person. Lower = stricter: more faces are logged as new people. Higher = looser: more faces count as a repeat. Picture cards show the distance between two faces: `0.2` (same person) – `1.0` (clearly different person). |
| Similarity Timeout (s) | `similarity_timeout_seconds` | `30` | How long, in seconds, a face is remembered. The same person seen again within this time is not logged again. Picture cards: `0 s`–`120 s`. |

### 🎞️ Frame gate tab

Decides which camera frames are searched for faces at all. Fewer frames means less CPU per camera.

| Field | Config key | Default | Description |
| ----- | ---------- | ------: | ------------ |
| Frame Min Diff | `frame_min_diff_threshold` | `15` | How much a frame must change from the last searched one to be searched for faces. Values below `1` are raised to `1` at startup. Picture cards: `1` (nothing moves) – `60` (several people close to the camera). |
| Check Frame Interval | `check_frame_interval` | `15` | At least this many frames lie between two frames sent to face detection under normal load. A change in between is not lost: the next allowed frame is still compared with the last searched one. Picture cards: every `1`–`60` frames. |
| Max Interval Multiplier | `check_interval_max_multiplier` | `4` | Under high load the interval widens up to `Check Frame Interval × this value`, and narrows again once the queue drains. The row shows the resulting range, for example `15–60` frames. |

The **Load shedding** fields under the picture have no picture:

| Field | Config key | Default | Description |
| ----- | ---------- | ------: | ------------ |
| High Load Ratio | `check_interval_high_load_ratio` | `0.8` | Share of the queue (`0`–`1`) that counts as high load. Above it, the check interval starts widening. |
| Low Load Ratio | `check_interval_low_load_ratio` | `0.4` | Share of the queue below which the check interval narrows back to its base value. |
| Max Queue Size | `check_interval_max_queue_size` | `400` | Frames waiting for face detection. The page shows both ratios as frame counts, for example `0.8 × 400 = 320` frames for high load. |

### 🚦 Rate limit tab

Caps how many new (non-duplicate) faces a camera may log in a rolling time window. It protects against a flood of new faces at a crowded event, which the frame gate and duplicate check cannot filter, because each face really is a new person.

| Field | Config key | Default | Description |
| ----- | ---------- | ------: | ------------ |
| Enable Capture Rate Limit | `capture_rate_limit_enabled` | `true` | Master switch for this tab. |
| Max Captures | `capture_rate_limit_max_captures` | `30` | New faces a camera may log within the window below. |
| Window (s) | `capture_rate_limit_window_seconds` | `60` | Length, in seconds, of the rolling window. The row shows the limit as faces per minute, which the picture cards (`5`–`120` faces per minute) are compared against. |

These are the **defaults for all cameras**. Set per-camera overrides on the Camera config page (`/config/camera`).

### ⚙️ General tab

| Field | Config key | Default | Description |
| ----- | ---------- | ------: | ------------ |
| Consumer Threads | `num_consumer_threads` | `3` | Face-detection threads per camera. |
| Use GPU (CUDA) | `use_gpu` | `false` | Runs face detection on a CUDA GPU instead of the CPU. |
| Age Estimation | `age_estimation_enabled` | `false` | Estimates and logs an approximate age for each detected face. |
| Enable Face-Recognition Logging | `loggin_enable_face_recognition` | `false` | Extra diagnostic logging for the face-recognition pipeline. |

### Where these are stored in `config.yaml`

The **Check Frame Interval**, **Load shedding** and **Rate limit** fields are stored under `face_recognition.guards` (`guards.check_interval.*`, `guards.capture_rate_limit.*`). **Frame Min Diff** is stored under `guards.frame_diff.frame_min_diff_threshold`. Every other field on this page is a flat key directly under `face_recognition:`. Per-camera overrides sent from the hub's camera metadata still use flat keys (`frame_min_diff_threshold`, `capture_rate_limit_enabled`, `capture_rate_limit_max_captures`, `capture_rate_limit_window_seconds`) and are merged into the `guards` structure automatically. No change is needed on the hub.

---

## 🎯 Face Tuning Tool (`/tools/face_tuning`)

Per-camera detection tuning, with a live pass/fail report and plain-language explanations for the install team, now has its own page: see the **[Face Tuning Tool Guide](face_tuning_guide.md)**.

---

## 📷 Configuring Cameras (`/config/camera`)

Camera setup has its own dedicated page in the worker's admin UI — `/config/camera` — with two sections reachable from a sticky sidebar: **📷 Camera List** and **🎛️ Camera Settings**. As on the Face Recognition page, most changes here require an **application restart** to take effect (the page shows this warning in the sidebar).

### 📷 Camera List

This table is only **editable** when **Camera Provider** (`Config → Commons`) is set to `local`. With any other provider, the hub owns the camera list, the fields here are shown **read-only**, and the page tells you where to switch it back if you need to edit locally.

> **Camera Provider = `hub`:** cameras are no longer typed in on this page at all — they are created once on the hub's **Camera Pool** page (`/workers/camera_pool`) and allocated to this worker from there. This page then simply mirrors what the hub has allocated, live, and updates without a restart when the allocation changes. See the **Managing the Camera Pool** section of the [ID Vision Hub Service Setup Guide](../hub/id_vision_hub_service_setup_guide.md) for how to add and allocate a camera.
>
> Two optional keys under `commons` in this worker's `config.yaml` control a diagnostic feature for this mode: `report_camera_lock` (`true`/`false`, default `false`) makes the worker tell the hub which camera(s) it is actively streaming, so the hub's Camera Pool page can show a lock status and warn about two workers claiming the same camera; `lock_reaffirm_interval_sec` (default `60`) is how often, in seconds, it repeats that report. Leave `report_camera_lock` off unless you specifically want this status visible on the hub.

| Column | Config key | Description |
| ------ | ---------- | ------------ |
| Id | `id` | Local identifier for the camera row. |
| Camera Code | `camera_code` | The camera's code as known to the rest of the system (numeric if it parses as a number, otherwise kept as text). |
| Title | `title` | Display name for the camera. |
| RTSP / Video Source | `rtsp_link` | The stream URL or path the worker reads frames from — an `rtsp://` URL, a Windows webcam device (`video=...`), or a local video file. |

Other controls on this table:
- **➕ Add Camera** / **✖** — add or remove a row. Rows left completely blank are dropped silently when you save.
- **📸 Preview** — fetches a live snapshot from that row's RTSP/Video Source right from the browser (via `/api/video_snapshot`), so you can confirm a stream URL works **before** saving the camera list.
- **⚙️ (per-camera overrides)** — expands an advanced row with per-camera settings that override the site-wide defaults from the **Configuring Face Recognition** section above, for that one camera only:

  | Field | Overrides | Behavior when left blank / "Inherit" |
  | ----- | --------- | -------------------------------------- |
  | Frame Min Diff | `frame_min_diff_threshold` | Uses the site-wide **Frame Min Diff** value |
  | Rate Limit | `capture_rate_limit_enabled` | Uses the site-wide **Enable Capture Rate Limit** switch |
  | Max Captures | `capture_rate_limit_max_captures` | Uses the site-wide **Max Captures** value |
  | Window (s) | `capture_rate_limit_window_seconds` | Uses the site-wide **Window (s)** value |

  Use this when one camera needs different motion sensitivity or capture pacing than the rest — for example, a camera pointed at a busy entrance versus one covering a quiet corridor.

**Setting these from Face Tuning instead:** the worker's **Face Tuning** tool (`/tools/face_tuning`) can capture a short burst of frames from a chosen camera, suggest values for these same per-camera fields based on what it sees, and save them with one click via its **Save Thresholds to Camera** button — instead of computing and typing them in here by hand. With **Camera Provider** set to `local`, this writes into the camera's row in `config.yaml`, same as editing it on this page. With **Camera Provider** set to `hub`, it instead saves to that camera's record on the hub's **Camera Pool** page and applies immediately on this worker, without an application restart — and because it's stored on the hub, the tuning is not lost if the camera is later reassigned to a different worker. See the **[Face Tuning Tool Guide](face_tuning_guide.md)** for a step-by-step walkthrough, plain-language explanations of each value with its min/max range, and guidance for profile/angled capture.

### 🎛️ Camera Settings

These apply to every camera (there is no per-camera override for this section).

| Field | Config key | Default | Description |
| ----- | ---------- | ------: | ------------ |
| Detection Size (w × h) | `det_size` | `640 × 640` | Frame size the face detector is prepared with. Larger sizes improve accuracy at range but cost more CPU/GPU per frame. |
| Best Resolution (w × h) | `best_Resolution` | `1280 × 720` | Resolution ceiling for the incoming stream. If the camera's actual resolution is larger, frames are scaled down to this size; it is also the resolution used when **Fetch Resolution From Source** is off, or when detecting the source resolution fails. |
| Image Retention (min) | `image_retention_minutes` | `120` | How long stored face-log images are kept before being deleted. |
| Connect Timeout (s) | `camera_connect_timeout_seconds` | `6` | How long to wait when connecting to a camera stream before treating the attempt as failed and retrying. |
| Display Frame Interval | `display_frame_interval` | `10` | Only relevant while **OpenCV Preview Window** is on — how many frames pass between window redraws. |
| Fetch Resolution From Source | `fetch_resolution_from_source` | `false` | ON: probes the camera to read its actual resolution at connect time (capped by **Best Resolution**), falling back to **Best Resolution** if the probe fails. OFF: skips the probe and uses **Best Resolution** directly, which connects faster. |
| Set Scale | `is_set_scale` | `true` | ON: the incoming stream is rescaled to the resolved width/height before processing, so every frame is a consistent size. OFF: the stream is processed at its native size. |
| OpenCV Preview Window | `enable_opencv_win` | `false` | Opens a local preview window on the machine running the worker (not in the browser) for debugging camera feeds on-site. Leave off in a normal unattended/headless deployment. |

---

## 🧠 Notes & Tips

- Always **run as Administrator**.
- The service runs Python inside the virtual environment located at:

  ```
  .venv\Scripts\python.exe
  ```

- The environment variable `RUNNING_AS_SERVICE=1` is automatically set.
- Logs (if enabled in the script) will appear as:

  ```
  service.log
  service_error.log
  ```

---

## 🧾 Example Workflow Summary

1. Create folder:

   ```
   C:\work_space\id_vision_worker
   ```

2. Copy:

   - `install_id_vision_worker_service.bat`
   - `id_vision_worker-0.0.26-py3-none-any.whl`
   - `wheelhouse\` folder
   - `run_id_vision_worker.bat`

3. Run script as **Administrator**
4. Choose:

   - Offline install (`1`)
   - Install service (`1`)

5. Start service

---

**Author:** Qasem Taheri
**Last Updated:** December 2026
