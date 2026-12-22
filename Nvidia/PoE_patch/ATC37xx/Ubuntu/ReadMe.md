# Fix KSZ9477 compatibility issues

### 1. Download ksz9477_kernel_5.15.tar.gz
### 2. Unzip the package and copy these patch files into /usr/lib/modules/5.15.148-tegra/kernel/drivers/net/dsa/microchip/.
### 3. Grant file permissions and changer owner : 
- sudo chown root:root ./*.ko 
### 4. Restart the system.

NOTED: ONLY FOR KERNEL 5.15
