The instructions to fetch **AOSP Android 13.0.0_r35** source code:

---

### ✅ Prerequisites (Ubuntu 20.04+ recommended):

1. Install required dependencies:
```bash
sudo apt update
sudo apt install git-core gnupg flex bison build-essential zip curl zlib1g-dev gcc-multilib g++-multilib \
    libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z-dev ccache libgl1-mesa-dev \
    libxml2-utils xsltproc unzip fontconfig
```

2. Install the `repo` tool (if you haven’t already):
```bash
mkdir -p ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
export PATH=~/bin:$PATH
```

---

### 📥 Fetching the Android 13.0.0_r35 source

1. Create a working directory:
```bash
mkdir android-13-r35
cd android-13-r35
```

2. Initialize the repo:
```bash
repo init -u https://android.googlesource.com/platform/manifest -b android-13.0.0_r35
```

3. Sync the source (this may take a while depending on your internet speed):
```bash
repo sync -c -j$(nproc)
```

---

### 🧭 Verify the version (optional)

To confirm the branch or check the manifest, you can run:
```bash
grep -r "platform/build" .repo/manifests/
```

Great! If you're interested in generating an **Android Emulator (Simulator) image** from AOSP (e.g. Android 13.0.0_r35), you’re essentially building a **generic x86 (or x86_64) image** that can be run inside the Android Emulator. Here's how you can do it:

---

### 🧰 Prerequisites (Make sure you’ve synced AOSP first)

Assuming you’ve already followed the steps to sync AOSP `android-13.0.0_r35`.

Also install the following extra dependencies (if you haven't):
```bash
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils
```

---

### 🛠️ Step-by-Step: Build Emulator Image

#### 1. **Set environment variables**
```bash
source build/envsetup.sh
```

#### 2. **Choose the emulator target**
Use `lunch` to choose the right target:
```bash
lunch aosp_x86_64-eng
```
Alternatively, if you want 32-bit (not common these days):
```bash
lunch aosp_x86-eng
```

#### 3. **Start the build**
```bash
make -j$(nproc) emulator
make -j$(nproc)
```
This will build everything, including the system image for the emulator.

---

### 🚀 Running the Emulator

Once built, you can run it like this:
```bash
emulator
```
Or more explicitly:
```bash
emulator -avd <your_avd_name> -writable-system
```

If you didn’t create a named AVD, just run:
```bash
emulator -no-window -show-kernel -verbose
```

> **Tip**: You can also find the `system.img`, `userdata.img`, and `ramdisk.img` in `out/target/product/generic_x86_64/`.

---

### 🧪 Optional: Create your own AVD config

To create a custom emulator instance:
```bash
avdmanager create avd -n my_android13 -k "system-images;android-33;google_apis;x86_64"
```
…but for AOSP builds, it’s usually better to run `emulator` directly on the built image.

