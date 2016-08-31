<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Manually Installing NVidia Drivers](#manually-installing-nvidia-drivers)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Manually Installing NVidia Drivers

Only do this if you see via `dmesg` that there is a [severe failure](https://gist.github.com/ProfessorKaos64/c52ecc75a466ced12d808f27bbf9e886) in your driver being loaded. 

via recover mode or SSH
```
sudo apt-get purge glx-alternative-nvidia
sudo apt-get update
sudo apt-get install -y glx-alternative-nvidia* libcuda1* libcuda1:i386* libegl1-nvidia* libgl1-nvidia-glx* libgl1-nvidia-glx:i386* libnvcuvid1* libnvcuvid1:i386*
```

The DKMS modules will rebuild during this process.