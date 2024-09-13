# Building and Installing LEDSpicer

## Install from the PPA or build from source code.

### Install from PPA (Ubuntu and derivatives only)
Follow the [PPA tutorial](https://launchpad.net/~meduzapat/+archive/ubuntu/ledspicer).

## Install from generated packages in GitHub.
You will find pre-compiled packages at the bottom of the lasted release [here](https://github.com/meduzapat/LEDSpicer/releases/latest) 
Just download:
* **(Mandatory)** The main program ledspicer_X.Y.Z-S_amd64.deb
* _(optional)_ Only if you have an ADAlight based hardware ledspicer-adalight_X.Y.Z-S_amd64.deb
* _(optional)_ Only if you have a Howler Controller ledspicer-howler_X.Y.Z-S_amd64.deb
* _(optional)_ Only if you have a LedWiz Controller ledspicer-ledwiz32_X.Y.Z-S_amd64.deb
* _(optional)_ Only if you have a NanoLed Controller ledspicer-nanoled_X.Y.Z-S_amd64.deb
* _(optional)_ Only if you have a PacDrive Controller ledspicer-pacdrive_X.Y.Z-S_amd64.deb
* _(optional)_ Only if you have a PacLed64 Controller ledspicer-pacled64_X.Y.Z-S_amd64.deb
* _(optional)_ Only if you have an Ultimate IO Controller ledspicer-ultimaio_X.Y.Z-S_amd64.deb

## Upgrading from already compiled directory from source.
To upgrade LEDSpicer from a .gz file, start over from [get the code](#get-the-code) step.
To upgrade LEDSpicer from git, you only need to:
- cd into the directly where you previously compiled LEDSpicer `cd ledspicer`
- pull changes `git pull`
- follow [Prepare tools](#prepare-tools)

## Install from source

### Assumptions
- Updated OS supporting C++11
- Updated libraries
- Installation directories:
    - `prefix=/usr`
    - Configs are located in `/etc`

_These assumptions are for this example, please adjust the values for your system, you can use any place you find convenient for your `prefix` and `etc` directories._

### Needed programs and libraries

#### Essential:
- `build-essential` (with a C++11 compiler)
- `pkg-config`
- `autoconf` (autotools)
- `libtool` (name may differ for other distributions)
- `aclocal`

*Note: Distros may or may not install these programs by default. If not, refer to the error/solution section.*

#### Libraries:
- `libusb-1.0`
- `tinyxml2 6.0`
- `libpthread-stubs0-dev`
- `libpulse-dev` (for PulseAudio plugin)
- `libasound2-dev` (for AlsaAudio plugin)
- `libpigpio-dev` (for RaspberryPi plugin)

Debian/Ubuntu-based systems can install them using:
```sh
sudo apt install build-essential pkg-config libtool libtinyxml2-dev libusb-1.0-0-dev libpthread-stubs0-dev -y
# optional for pulseaudio plugin:
sudo apt install libpulse-dev -y
# optional for pipewire plugin (still BETA):
sudo apt install libpipewire-0.3-dev -y
# optional for raspberry GPIO plugin:
sudo apt install pigpio -y
```
## Compiling
### Get the code
There are two recommended ways to get the code:

1. **Using Git (Recommended):**

   Install Git if it's not already installed:

   ```sh
   sudo apt install git -y
   ```

   Clone the code locally:

   ```sh
   git clone https://github.com/meduzapat/LEDSpicer.git
   ```

2. **Download the tar.gz File and Decompress:**

   You can also download the tar.gz file from the following link and decompress it:

   [Download LEDSpicer Latest Release](https://github.com/meduzapat/LEDSpicer/archive/refs/tags/latest.tar.gz)

   After downloading, decompress the file using:

   ```sh
   wget https://github.com/meduzapat/LEDSpicer/archive/refs/tags/latest.tar.gz
   tar -xvzf latest.tar.gz
   ```

**Note:** Replace `latest` with the actual version number if needed. The version `0.6.3.1` is just an example; ensure you are using the latest release version available on the GitHub repository.

_Both methods will retrieve the same code; choose the one you prefer._

### Prepare tools

#### 1. Run autogen to generate configure script.

```sh
cd LEDSpicer # (or whatever the name you used to get the source code)
./autogen.sh
```

#### 2. Then run configure, the prefix and systconf can be other directories.

I just used the most common ones.
You will need to add here any LED controller hardware you want to include (you can add multiple controllers)

##### LED controllers.
- `--enable-nanoled` Enables the output plugin nanoled \[default=no]
- `--enable-pacdrive` Enables the output plugin pacdrive \[default=no]
- `--enable-pacled64` Enables the output plugin pacled64 \[default=no]
- `--enable-ultimateio` Enables the output plugin ultimateio \[default=no]
- `--enable-ledwiz32` Enables the output plugin ledwiz32 \[default=no]
- `--enable-howler` Enables the output plugin WolfWare Tech Holder \[default=no]
- `--enable-raspberrypi` Enables the output plugin RaspberryPi GPIO (only on That platform) \[default=no]
- `--enable-adalight` Enables the output plugin Adalight \[default=no]

##### MiSTer Systems.

If you are compiling for MiSTer FPGA systems, you will need to enable the mister-flag, this will change the logic in `processlookup` to coordinate with the MiSTer menu and cores.
- `--enable-mister` Enables the MiSTer mode for mister systems.

For more details, run `./configure --help`

Run:
```sh
./configure CXXFLAGS='-g0 -O3' --prefix=/usr --sysconfdir=/etc 
```
_Don't forget to add the devices here._

##### Possible errors.

- Error:
```sh
./autogen.sh 
configure.ac:24: error: possibly undefined macro: AC_LIBTOOL_DLOPEN
      If this token and others are legitimate, please use m4_pattern_allow.
      See the Autoconf documentation.
autoreconf: /usr/bin/autoconf failed with exit status: 1
```
- Solution:
```sh
apt install libtool
```
- Error:
```
bash: pkg-config: command not found
```
- Solution:
```sh
apt install pkg-config
```
- error:
```sh
configure: error: pigpio.h header not found.
```
- Solution:
install the raspberry library.

- Error:
```
./autogen.sh
configure.ac:1: error: Autoconf version 2.71 or higher is required
```
- Solution:
Edit the file configure.ac and in the first line replace 2.71 with 2.69
```
nano configure.ac
```

- Error (same for any other library):
```sh
checking for PTHREADSTUBS... no
configure: error: pthread development library not found.
```
- Solution:
```sh
apt install libpthread-stubs0-dev
```

- Error:
```
configure: error: libpulse development library not found.
```
- Solution:
This is due to the missing sound library (same for ALSA) if you want pulse audio plugin, install the library (is on the section #libraries)
if you don't want any audio plugins add this to the end of configure:
```
--disable-pulseaudio  --disable-alsaaudio
```
- Error: missing or incorrect tinyxml2 library:
- Solution:
Check the version of tinyxml, it should be 6 or more
use this command to find it:
```sh
pkg-config --short-errors --modversion tinyxml2
```

If you get an error, go back to step #1 and check that you don't missed anything, or contact me on Discord, FB or by email (check footer).

#### 3. Compile and Install.

Compile running:
```sh
make
```

Install running:
```sh
sudo make install
```

#### 4. Set rights for normal users.
_this step is optional if you want to run as ROOT, ROOT already have access to the USB, inputs and everything_

##### Add your user to users and input groups.

```sh
sudo usermod -aG users user #replace user with your username
sudo usermod -aG input user #replace user with your username
```
if you are using serial devices like some ADA hardware add this:
```sh
sudo usermod -aG dialout user #replace user with your username
```
For Raspbery Pi if you are using the GPIO your user need to be in the gpio group:
```sh
sudo usermod -aG gpio user #replace user with your username (ex pi)
```

##### Copy 21-ledspicer.rules rules file.

```sh
sudo cp /usr/share/doc/ledspicer/examples/21-ledspicer.rules /etc/udev/rules.d/
sudo chmod 744 /etc/udev/rules.d/21-ledspicer.rules
sudo udevadm control --reload-rules && udevadm trigger
```

#### 5. Copy and edit config.

```sh
sudo cp /usr/share/doc/ledspicer/examples/ledspicer.conf /etc
```

Now you need to edit your config file with your hardware values or use [LEDSpicerUI](https://github.com/meduzapat/LEDSpicerUI) (very experimental) to create one for you.
Follow [this guide](https://sourceforge.net/p/ledspicer/wiki/Configuration/) if you need help.

#### 6. Tests.

After this you will be all set, to test the program run this:
```sh
ledspicerd -v
```

and to test the configuration run:
```sh
ledspicerd -d
```

to test a profile run:
```sh
ledspicerd -p default  # change default with any other profile.
```

## Uninstalling

Then from the installation directory:
```sh
sudo make uninstall
```

## (Very Optional) Running as Root at boot.
If you really want to run ledspicerd at boot AS root you can use the service file I added to the example's directory, just keep in mind that the pulseaudio plugin will not work on a multi-user environment.
```sh
sudo cp /usr/share/doc/ledspicer/examples/ledspicerd.service /etc/systemd/system
sudo systemctl enable ledspicerd.service
```
After that, ledspicerd will load on boot as root.
You can start/stop or restart it with:
```sh
sudo service ledspicerd start
sudo service ledspicerd stop
sudo service ledspicerd restart
```

## Issues
### Stretch based retropie
I found that on raspberry pi based systems sometimes the libraries are not at the last version, for example the tinyxml2 provided is 4.x and ledspicer needs 6.x
To solve this, you can download the tinyxml code and compile it over the other and then edit the tinyxml2.pc file to match the version and new path, or get an already compiled package for rpi.
[For more details click here](https://sourceforge.net/p/ledspicer/wiki/Issues%20with%20tinyxml2%20on%20retroarch/)
### Running LEDSpicer as root
I found an issue if you run the program as root, the pulseaudio plugin gets no input, that is because the user and root are different users, I'm working to solve this by added the user ID on the config and relax the running user to that user, but for now the only two solutions are: run the program as the user, or run pulseaudio system-wide.
### Running LEDSpicer as non-root
If you run the program as a normal user, you will need to give rights to your user to access any hardware you want to use, USB is mandatory, then inputs devices if you use the input plugins, if you get an error about not opening a device most likely is rights or wrong config.
### Raspberry Pi
If you encounter this error while running the program as a normal user:
```txt
Initializing Device Raspberry PI GPIO
2024-09-12 03:25:07 initCheckPermitted: 
+---------------------------------------------------------+
|Sorry, you don't have permission to run this program.    |
|Try running as root, e.g. precede the command with sudo. |
+---------------------------------------------------------+


Program terminated by error: Failed to initialized Raspberry PI GPIO
```
This occurs because your user does not have access to the GPIO hardware. Running the program as root (using `sudo`) is a quick solution, but you can also create a udev rule to allow members of the `gpio` group to access `/dev/mem` without requiring root privileges.

To do this, follow these steps:
1. **Create a udev rule:**
    Open a new udev rule file in the editor:
    ```sh
    sudo nano /etc/udev/rules.d/99-dev-mem.rules
    ```
2. Add the following line:
    ```txt
    SUBSYSTEM=="mem", KERNEL=="mem", GROUP="gpio", MODE="0660"
    ```
3. Reload the udev rules or reboot:
    To apply the changes immediately, run:
    ```sh
    sudo udevadm control --reload-rules
    sudo udevadm trigger
    ```
    Alternatively, you can reboot the system:
    ```sh
    sudo reboot
    ```
    These steps should grant the necessary permissions for your user to access the GPIO hardware without running the program as root.