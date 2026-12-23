# HOLO-LAB

**Take robots apart with your hands, see every part inside, and ask an AI what each part does.**

HOLO-LAB is an interactive, Iron-Man-style teardown lab for robots that runs in the web browser. Spread your hands in front of a webcam and a robot explodes into its parts. Push your palm forward to x-ray it, then point at a motor, gearbox, sensor or battery to fly inside it. An AI guide (Claude) explains any part you are looking at. The 3D model can also act as a live digital twin of a real robot over ROS.

![Humanoid in hologram view, exploded, with neural links from sensors to the AI computer to the motors](docs/screenshots/humanoid-hologram-neural.jpg)

---

## Demo

[![HOLO-LAB demo: exploding a humanoid, neural links, flying into a cobot actuator, a live digital twin, fault-hunt training and the report](docs/demo.gif)](docs/demo_full.mp4)

**[▶ Watch the full walkthrough (MP4, 6 min, with voice-over)](docs/demo_full.mp4)**: why we built HOLO-LAB, and how a student, a teacher, a technician and a researcher each use it.

Shorter versions: [2-min narrated overview](docs/demo_narrated.mp4) · [1-min silent demo](docs/demo.mp4)

The recording is driven by mouse and keyboard; with a webcam, hand gestures do the same things (spread to explode, point and hold to fly in, push to x-ray).

## Screenshots

| | |
|---|---|
| ![Cobot base actuator taken apart, with every part numbered](docs/screenshots/cobot-actuator-teardown.jpg) | ![Quadruped mirrored as a live digital twin, with joint angles](docs/screenshots/quadruped-live-twin.jpg) |
| **Fly into any assembly.** Here, the cobot's base actuator: motor, planetary gears, bearing and encoder, all numbered and explained. | **Live digital twin.** The robot dog walks with its 12 joint angles streamed live, from the simulator or a real robot over ROS. |
| ![Fault hunt training activity with the joint readings table](docs/screenshots/fault-hunt-training.jpg) | ![AGV exploded into its drive modules, lift unit and controller](docs/screenshots/agv-exploded.jpg) |
| **Fault hunt.** One joint has a hidden fault; trainees find it from the robot's motion and the joint readings. | **Exploded view.** An automated guided vehicle with its drive modules, jacking lift unit and controller. |

---

## Why we built it

Learning how a robot works usually means reading datasheets, watching videos or opening expensive hardware that few students can touch. The inside of a robot (actuators, gear trains, encoders, wiring, the compute and power systems) stays abstract.

HOLO-LAB makes that inside visible and hands-on:

- **Safe and free to explore:** take apart a humanoid or a cobot as often as you like, with nothing to break and no lab access needed.
- **Natural interaction:** hand gestures and voice instead of menus, much closer to handling a real object.
- **Connected to real robots:** the same model can mirror a real robot's joint states over ROS, so theory and hardware meet on one screen.
- **Measured learning:** built-in training activities and user-study logging make it usable for teaching and for human-robot-interaction (HRI) research.

## Who it is for

| Audience | How they use it |
|---|---|
| **Students** (robotics, mechatronics, mechanical, electrical) | Explore how real robot architectures are built; test themselves with the quiz, fault hunt and rebuild activities. |
| **Teachers and trainers** | Run a live class where every student's screen follows the instructor, then print a report of each session. |
| **Industry onboarding and maintenance training** | Teach technicians the parts of a cobot, AMR or AGV, and practise diagnosing joint faults before working on real equipment. |
| **Robotics engineers and ROS developers** | Load their own robot (URDF or CAD) and see it as a live digital twin driven by `/joint_states`. |
| **HRI and education researchers** | Compare gesture, mouse and video learning conditions using the built-in event logging and System Usability Scale (SUS) survey. |
| **Outreach and exhibitions** | A hands-free, high-impact demo that explains robotics to non-experts. |

## Features

**Explore**
- Six detailed robots: collaborative arm, humanoid, AMR, AGV, quadruped and drone, each with a numbered parts list (bill of materials).
- Hand-gesture control in the browser (MediaPipe), with mouse and keyboard as a fallback.
- Exploded view, x-ray and fly-in focus on any assembly, in hologram or realistic rendering.
- **Neural links** view showing signal paths: sensors → computer → motors.

**AI**
- **Ask AI:** ask by text or voice about any part; answers can be read aloud.
- **Photo AI:** photograph any machine; Claude identifies it, labels the visible parts on the photo and lists what is probably inside.
- **JARVIS voice mode:** hands-free commands ("explode", "show the battery", "switch to the humanoid", "start the twin") and spoken questions.

**Digital twin and your own robots**
- **Live digital twin:** mirrors a robot's joints from a ROS `sensor_msgs/JointState` topic via rosbridge, from a built-in motion simulator, or from manual sliders. Working actuators glow with load.
- **URDF loader:** load a ROS robot package (STL / DAE / OBJ / GLB meshes); its joints work with the live twin.
- **CAD loader:** drop a `.glb`, `.gltf`, `.stl` or `.obj` file and take it apart.

**Teach and train**
- **Quiz:** find named parts and part categories against the clock.
- **Fault hunt:** one joint is given a hidden fault (overheating, jam, encoder noise, lost communication, worn gearbox); find the joint, name the fault and learn the real-world fix.
- **Rebuild:** put an assembly back together in the correct order (inner parts, then casings, then fasteners).
- **Class mode:** an instructor shares a 5-letter code; students' views follow live, with broadcast messages.
- **AR mode:** place the robot in the room at real size with WebXR (ARCore Android phones, Meta Quest).
- **Report:** a printable / PDF summary with a screenshot, bill of materials, training scores, AI questions and answers, and study results.

**Research**
- Session logging (parts opened, gestures, AI questions, quiz, fault and rebuild results) with CSV export, and the System Usability Scale survey.

## Getting the code

The source code is private. This repository is a showcase: it shows what HOLO-LAB does through screenshots and demo videos.

For a live demo, a collaboration or access to the code, contact me through my GitHub profile: [@shridevikammar1023-jpg](https://github.com/shridevikammar1023-jpg).

## Built with

Three.js · MediaPipe Hand Landmarker · WebXR · Web Speech API · Flask · Anthropic Claude API · ROS 2 / rosbridge

## Notes

- The built-in robots are representative models made for teaching. They are not manufacturer CAD or official specifications. The humanoid follows the publicly shown layout of humanoids such as Tesla Optimus and is not affiliated with or endorsed by Tesla.
- AI answers and Photo AI labels can be wrong; positions on photos are approximate.
- AR needs a WebXR-capable device (Chrome on an ARCore Android phone, or the Meta Quest browser). iPhone Safari does not support WebXR AR.

## License

© 2026 Shridevi Kammar. All rights reserved. The screenshots, videos and descriptions in this repository may not be copied, reused or used to train machine-learning models without written permission. See [LICENSE](LICENSE).
