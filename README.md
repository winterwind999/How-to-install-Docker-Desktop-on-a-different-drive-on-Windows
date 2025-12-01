# Installing Docker Desktop on a Different Drive (Windows)

If you want to install **Docker Desktop** on a drive other than `C:`, follow these steps.

---

## 📌 Step 1 — Run Command Prompt as Administrator
Open **Command Prompt (cmd)** with administrator privileges.

---

## 📌 Step 2 — Navigate to the Installer Location
The installer is usually in your **Downloads** folder:

```cmd
cd %UserProfile%\Downloads
```

---

## 📌 Step 3 — Install Docker Desktop to a Custom Drive
```cmd
start /w "" "Docker Desktop Installer.exe" install -accept-license --installation-dir=D:\Docker --wsl-default-data-root=D:\Docker\images
```

---

## 📁 Folder Explanation
- D:\Docker → Installation directory for Docker Desktop
- D:\Docker\images → Location where WSL2 Docker images and containers will be stored

---

## ✅ Notes
- Make sure the target drive has enough space.
- You must run the command as administrator.
- Adjust the drive letters and folder paths if needed.
