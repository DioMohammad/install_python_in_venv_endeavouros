# install_python_in_venv_endeavouros
This repository provides step-by-step instructions to install and use a specific Python version inside a virtual environment (venv) on EndeavourOS and Arch Linux.
<br><br>

# Steps:
## 1. Update & Install Dependencies
```bash
sudo pacman -Syu
sudo pacman -S --needed base-devel openssl zlib ncurses readline sqlite gdbm bzip2 expat xz tk libffi wget mpdecimal
```
> Arch-based distributions do not support partial system upgrades. Complete the system update before installing dependencies.

<br><br>

## 2. Download & Compile a Specific Python Version
```bash
cd /tmp
```
> `/tmp` is a temporary directory on Linux. Its contents may be cleared when the system reboots. We will download and compile the source files here.

<br>Download and extract Python<br>Replace `3.13.13` with the version you need:
```bash
wget https://www.python.org/ftp/python/3.13.13/Python-3.13.13.tgz
tar -xf Python-3.13.13.tgz
```

<br>Compile and install Python
```bash
cd Python-3.13.13
./configure --enable-optimizations
make -j$(nproc)
sudo make altinstall
```
> We use `make altinstall` instead of `make install` to avoid overwriting the system's default `python3`. The default installation prefix is `/usr/local`.

<br><br>

## 3. Create a Virtual Environment
You can name your venv. Here we use `myenv`.
```bash
cd ~
/usr/local/bin/python3.13 -m venv myenv
```
> If you install a different major/minor Python version, replace `python3.13` with the corresponding executable name.

<br><br>

## 4. Activate the Environment
```bash
source myenv/bin/activate
```
<br><br>

## 5. Verify Python Version
```bash
python --version
```
Expected output for this example:
```text
Python 3.13.13
```
Verify that the main optional modules are available:
```bash
python -c "import ssl, sqlite3, bz2, lzma, ctypes, tkinter, readline, decimal; print('OK')"
```
<br><br>

## 6. Deactivate the Environment
```bash
deactivate
```

> EndeavourOS and Arch Linux are rolling-release distributions. After a major system library update, a locally compiled Python installation may need to be rebuilt. Install Python packages inside your virtual environment instead of modifying the system Python with pip.
