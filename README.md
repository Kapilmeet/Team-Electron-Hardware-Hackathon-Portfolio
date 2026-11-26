# Team Electron Hardware Hackathon Portfolio

A unified portfolio repository linking all hardware, robotics, PCB, and AIoT projects via Git submodules.

## Linked Repositories

| Project | Repository | Local Path |
| :--- | :--- | :--- |
| **LineFollower** | [NikunSinghal/LineFollower-](https://github.com/NikunSinghal/LineFollower-) | [`LineFollower/`](./LineFollower) |
| **AIoT Cavitation Detection & Adaptive Control** | [Kapilmeet/AIoT-Cavitation-Detection-and-Adaptive-Control](https://github.com/Kapilmeet/AIoT-Cavitation-Detection-and-Adaptive-Control) | [`AIoT-Cavitation-Detection-and-Adaptive-Control/`](./AIoT-Cavitation-Detection-and-Adaptive-Control) |
| **ARM-PCB** | [Team-RoboManipal-RoboCup/ARM-PCB](https://github.com/Team-RoboManipal-RoboCup/ARM-PCB) | [`ARM-PCB/`](./ARM-PCB) |
| **CAD-files** | [YashYashasZ/CAD-files](https://github.com/YashYashasZ/CAD-files) | [`CAD-files/`](./CAD-files) |

## Cloning This Repository

To clone this repository along with all linked submodules:

```bash
git clone --recurse-submodules https://github.com/Kapilmeet/Team-Electron-Hardware-Hackathon-Portfolio.git
```

If you have already cloned the repository without `--recurse-submodules`, initialize and fetch the submodules with:

```bash
git submodule update --init --recursive
```

To pull the latest commits from all linked repositories:

```bash
git submodule update --remote --merge
```
