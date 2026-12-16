# Fixing the PoE Anomaly Patch

### Enter root enviroment
 $ sudo -s
### Extract file
 $ tar xvf ./atc3760_ksz9477_errata_service.tar.gz
## Copy the extracted files to the specified path. 
 $ cp -af atc3760_ksz9477_errata_service/* /
## Enable the new errata service
 $ systemctl enable atc3760_ksz9477_errata_service
## Restart the new errata service
 $ systemctl start atc3760_ksz9477_errata_service
