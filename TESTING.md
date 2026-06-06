# Testing Guide

## Setup

Activate the virtual environment before running anything:

```bash
source /home/slamo/venv/bin/activate
cd /home/slamo/Downloads/facerecon
```

---

## 1. Verify dependencies

```bash
python -c "import cv2, face_recognition, numpy; print('All OK')"
```

Expected output: `All OK`

---

## 2. Run the system

```bash
python face_recognition_advanced.py
```

**What to check:**
- [ ] Window opens with camera feed
- [ ] Top bar shows "FACE RECOGNITION [ADVANCED]"
- [ ] Status shows known + detected count

**Test training with category:**
1. Press `N` — enter a name in the terminal
2. Press `E` (Employee), `V` (VIP), or `I` (Visitor) to pick a category
3. Press `SPACE` 10 times to capture samples
4. Press `ENTER` to finish

**Check box colors:**
- Employee → green box
- VIP → gold box
- Visitor → blue-orange box
- Unknown → red box

**Check photo saved:**
```bash
ls face_data/photos/
```
Should show a `YourName_timestamp.jpg` file.

**Test attendance tracking:**
- Walk in front of camera a few times
- Press `S` — should show today's attendance with first/last seen times

**Test unknown alert:**
- Show an untrained face
- Wait 10 seconds — check `face_data/photos/` for `unknown_timestamp.jpg`

**Test CSV export:**
- Press `R` — should create `attendance_YYYY-MM-DD.csv` in the project folder
```bash
cat attendance_$(date +%Y-%m-%d).csv
```

**Quit:** Press `Q`

---

## 3. Check the database directly

```bash
sqlite3 face_data/face_database.db
```

```sql
SELECT * FROM persons;
SELECT * FROM attendance;
SELECT * FROM unknown_alerts;
.quit
```

---

## Common issues

| Problem | Fix |
|---------|-----|
| `No module named 'cv2'` | Make sure venv is activated |
| `No module named 'face_recognition'` | `pip install face-recognition` |
| `No module named 'pkg_resources'` | `pip install "setuptools<74"` |
| Camera not found | Check another app can open the camera |
| Low FPS | Edit `process_every_n_frames = 4` in the script |
| Low accuracy | Capture 15–20 samples, vary angles |
