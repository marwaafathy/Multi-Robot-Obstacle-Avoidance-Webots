Webots-Robots-Project/
│
├── robots/
│   ├── robot1.py
│   ├── robot2.py
│   ├── robot1.wbt 
│   └── robot2.wbt
│
├── worlds/
│   └── multi_robot_world.wbt 
│
├── README.md
├── .gitignore
└── demo.gif
# Multi-Robot-Obstacle-Avoidance-Webots
Autonomous multi-robot navigation system in Webots simulation. Two robots follow a black line while detecting and avoiding obstacles - including walls AND each other - using 6 proximity sensors and 3 ground sensors. Built with Python.

#  Multi-Robot Line Following & Obstacle Avoidance

##  Description
This project implements **two robots** in Webots that:
- Follow a black line on white background
- Avoid collisions with walls
- Avoid collisions with **each other** using proximity sensors
- Return to line tracking after obstacle avoidance

##  Features
- Real-time obstacle detection using 6 proximity sensors
- Line tracking using 3 ground sensors
- State machine architecture (LINE mode / AVOID mode)
- Smooth turning with debouncing
- Robot-to-robot collision avoidance

##  Technologies
- **Webots** (R2023a or later)
- **Python** (controller script)

##  How to Run
1. Open Webots
2. Load the world file
3. Run simulation
4. Watch robots navigate without collisions!

##  Sensor Configuration
| Sensor Type | Names |
|------------|-------|
| Line Sensors | gs0, gs1, gs2 |
| Proximity | ps0, ps1, ps2, ps5, ps6, ps7 |

##  Parameters
| Parameter | Value |
|-----------|-------|
| Base Speed | 3.0 |
| Turn Speed | 2.0 |
| Obstacle Threshold | 80-200 |

##  Demo
![Demo](demo.gif.mp4)

##  Author
[Marwa Fathy ]
[LinkedIn: [Marwa Fathy](https://www.linkedin.com/in/marwaa-fathy-8b1938339)]
