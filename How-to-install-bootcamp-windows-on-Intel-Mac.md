### Prerequisites
- a working Windows system (e.g. a PC or a parallels on a Mac)
- an external SSD to install Windows (preferably 512GB or larger)
- another USB drive to store bootcamp drivers

### Download Bootcamp drivers.

- Go to __Applications --> Utilities --> Boot Camp Assistant__ (or use Spotlight)
- In the Finder menu, go to __Action --> Download Windows Support Software__
- Save this __WindowsSupport__ folder to a USB storage.

### Prepare Win10 iso images
- [How to download Win10 iso from Microsoft](https://extrememanual.net/11832)
- [cheroub only] Use the iso image cheroNAS::Depot/Win10onUSB/Win10_2004_Korean_x64.iso.

### Run Rufus.
- Download one from [Rufus Official Homepage](https://rufus.ie/).
- [cheroub only] Use the one at heroNAS::Depot/Win10onUSB/rufus-3.20.exe
- Set as below:

![rufus](https://user-images.githubusercontent.com/7474651/185745889-2987cec1-2a38-408e-bff0-8f2446436cf6.jpg)

### Reboot on your external SSD.
- Hold Option key while booting, and choose EFI.

### Install Bootcamp drivers.
- Run USB>WindowSupport/BootCamp/Setup.exe. (This is the best if done successfully.)
- If it hangs up while enumerating drivers, try the following.
  - Run command tool as administrator.
  - Run all msi or exe files under USB>WindowSupport/BootCamp/Drivers from command line, except the one that hangs up, starting with the following:
```
  cd <DriverLetter>:\WindowsSuport\BootCamp\Drivers\Apple
  BootCamp.msi
```
