Welcome to the TensorFlowGPUonUbuntu wiki!

# Installing Ubuntu 16.04 LTS on an Alienware Aurora R5 with NVIDIA GPU support (Dual boot Windows)


I have compiled these instructions from my succesful installation on Nov 25.

Would you be happy to live without Windows? If not use Dual Boot.

This procedure is inspired from this DELL support page : http://www.dell.com/support/article/uk/en/ukbsdt1/SLN301754/en

You can refer to the link above for additional steps and to see useful screenshots. However, please, make sure to take care about the GPU-related steps below.


# Re-installing Windows 10 with BIOS Secure Boot to OFF

First, check that have only one disk installed in your machine. I have found that having one disk only makes it easier to re-install Windows.

Secondly, an important step is to create two USB Recovery disks. Use two USB memory sticks bigger than 16 GB supporting the USB 3.0 standard (file copy will be much faster).
Use the first one to create a recovery disk for Windows 10, as a backup if the installation does not go as expected or if you want to get rid of Ubuntu.
And use the second USB stick to create a USB installation stick for Ubuntu. I used Rufus to create it.
Do not hesitate to backup your important files from windows.

Shrink the windows partition to split the HDD space in half.

If Windows was not installed with BIOS secure boot enabled, then, you can safely skip these steps to the "Installing Linux Ubuntu" section below.

In the BIOS (accessed by pressing F2 on computer startup) under SATA operation set AHCI. Also, set the BIOS to use the UEFI Boot mode, Secure Boot to Off and set the Boot setting option Legacy to Off.

Plug the USB stick into the machine and reboot the computer.
On startup, press F12 to choose to boot over the USB stick and re-install Window 10.


# Installing Linux Ubuntu 16.04 LTS next to Windows 10

Shutdown the computer and remove the NVIDIA **GPU** from the Desktop machine and plug your computer monitor into the only available Display Port at the back of the Central Unit.

This will allow us to use the default CPU display drivers when installing Ubuntu.


Now use the USB memory stick to install Ubuntu.
You can refer to the link to the DELL on how to partition your Hard-drive disk.
When installing Ubuntu, I created 3 other partitions inside the partition I freed under windows: "boot",  "/" and "swap".

# Configuring NVIDIA GPU Support in Ubuntu 

After Ubuntu is installed, restart the machine and choose to use Ubuntu. Now install the NVIDIA drivers using this command:


    sudo add-apt-repository ppa:graphics-drivers/ppa
    sudo apt-get update
    sudo apt-get install nvidia-375


(Note that the NVIDIA-CUDA-TOOLKIT package installs the Cuda compilation tools, release 8.0. This is useful for developing high performance computing routines. I am installing this because I am interested in improving my Machine Learning and Deep Learning skills)

Shutdown the computer and insert your NVIDIA GPU back into the machine.
Reboot the machine again to Ubuntu and run the following command to validate the GPU installation:
nvidia-settings

This command should open a configuration window listing your current GPU.

Et voila!