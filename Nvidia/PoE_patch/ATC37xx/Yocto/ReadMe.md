# Fixing the PoE Anomaly Patch

### 1. Enter root enviroment
	$ sudo -s
### 2. Extract file
	$ tar xvf ./atc3760_ksz9477_errata_service.tar.gz
### 3. Copy the extracted files to the specified path. 
	$ cp -af atc3760_ksz9477_errata_service/* /
### 4. Enable the new errata service
	$ systemctl enable atc3760_ksz9477_errata_service
### 5. Restart the new errata service
	$ systemctl start atc3760_ksz9477_errata_service
