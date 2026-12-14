# RoboHiTec OS student installers

This repository holds ready-to-install RoboHiTec OS packages for student PCs. It contains installers only, no source code.

## Install or update

On a student PC (Ubuntu 22.04, 64-bit x86), open a terminal and run:

```bash
curl -fsSL https://github.com/RoboHiTec/robohitec-os-releases/releases/latest/download/install.sh | bash
```

The command downloads the newest release, checks it is not damaged, and installs it. It asks for the PC's password once to install the ROS 2 and Gazebo packages. Run the same command again to update.

The page then opens from the RoboHiTec OS icon, and starts by itself when the student logs in.
