<div align="center">
  <img src="assets/hero.svg" width="100%" alt="Pruthvi Geedh. Robotics engineer solving real-world deployment problems. Animated Tadashi robots: arms stacking, Spot dragging a tyre, a G1 humanoid and a delivery drone."/>

  <p>
    <a href="https://pruthvigeedh.com"><img src="https://img.shields.io/badge/Website-0A0A0A?style=for-the-badge&logo=framer&logoColor=white" alt="Website"/></a>
    <a href="https://linkedin.com/in/pruthvigeedh"><img src="https://img.shields.io/badge/LinkedIn-0A0A0A?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
    <a href="https://x.com/pgeedh99"><img src="https://img.shields.io/badge/X-0A0A0A?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
    <a href="https://pruthvigeedh.substack.com"><img src="https://img.shields.io/badge/Newsletter-0A0A0A?style=for-the-badge&logo=substack&logoColor=white" alt="Substack"/></a>
  </p>
</div>

## About

**Physical AI is advancing fast, but almost none of it reaches a real factory floor.** That gap is where I work: taking models that succeed in simulation and making robots that succeed in production.

<table>
  <tr>
    <td width="33%" valign="top"><b>Robot learning</b><br/><sub>VLA models, world models and imitation learning</sub></td>
    <td width="33%" valign="top"><b>Autonomy</b><br/><sub>Perception, SLAM and navigation</sub></td>
    <td width="33%" valign="top"><b>Deployment</b><br/><sub>Sim-to-real and debugging on real hardware</sub></td>
  </tr>
</table>

Today I lead solutions engineering at Neuracore, and I founded ARTHÉ, an open-source robotics community. No hype: I publish the results, [including where the robot fails](https://github.com/pgeedh/yolo-act#where-the-robot-fails).

<div align="center">
  <table>
    <tr>
      <td align="center" width="20%"><a href="https://www.neuracore.com/"><img src="assets/logo-neuracore.svg" width="100%" alt="Neuracore"/></a></td>
      <td align="center" width="20%"><a href="https://www.rca.ac.uk/research-innovation/research-centres/rca-robotics-laboratory/"><img src="assets/logo-rca.svg" width="100%" alt="RCA Robotics Lab"/></a></td>
      <td align="center" width="20%"><a href="https://www.bristolroboticslab.com/"><img src="assets/logo-brl.svg" width="100%" alt="Bristol Robotics Lab"/></a></td>
      <td align="center" width="20%"><a href="https://www.bristol.ac.uk/"><img src="assets/logo-bristol.svg" width="100%" alt="University of Bristol"/></a></td>
      <td align="center" width="20%"><a href="https://mu.ac.in/"><img src="assets/logo-mumbai.svg" width="100%" alt="University of Mumbai"/></a></td>
    </tr>
  </table>
</div>

## Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://tadashi.pruthvigeedh.com"><img src="assets/cards/tadashi.webp" width="100%" alt="Tadashi home page"/></a>
      <h3><a href="https://tadashi.pruthvigeedh.com">Tadashi</a></h3>
      <sub><b>Research tooling · LaTeX · AI</b></sub><br/><br/>
      The research operating system for robotics. Find new arXiv papers, ask any paper a question and get cited answers, organise your reading list, and write your own in a LaTeX editor with inline AI commands.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/pgeedh/OpenVelo"><img src="assets/cards/openvelo.webp" width="100%" alt="OpenVelo analysing a rider's joint angles and back shape"/></a>
      <h3><a href="https://github.com/pgeedh/OpenVelo">OpenVelo</a></h3>
      <sub><b>MediaPipe · RTMPose · computer vision</b></sub><br/><br/>
      Open-source bike fitting from a 30-second phone video. Tracks your joints through every pedal stroke and returns measured angles with confidence ranges and a ranked plan for saddle, reach and bars. Runs offline.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/pgeedh/yolo-act"><img src="assets/cards/yolo-act.webp" width="100%" alt="Simulated two-arm cube handover by the YOLO-Act policy"/></a>
      <h3><a href="https://github.com/pgeedh/yolo-act">YOLO-Act</a></h3>
      <sub><b>YOLO26 · ACT · imitation learning · MuJoCo</b></sub><br/><br/>
      A pretrained object detector retrained to control two robot arms. 74% success over 500 simulated episodes with 13.5M parameters, against 83% for LeRobot's 51.6M ACT. <a href="https://huggingface.co/PruthviGeedh/yolo-act-aloha-transfer">Weights</a> and code are open.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/pgeedh/GeminiRobotics-InsightHub"><img src="assets/cards/gemini.webp" width="100%" alt="A humanoid manipulating a lamp with a dexterous hand"/></a>
      <h3><a href="https://github.com/pgeedh/GeminiRobotics-InsightHub">Gemini Robotics Playbook</a></h3>
      <sub><b>Gemini Robotics ER 2.0 · VLA 2.0 · ROS 2</b></sub><br/><br/>
      A developer cookbook for Google DeepMind's Gemini Robotics: 31 prompt cards for spatial grounding, grasping, motion planning and safety, a ROS 2 bridge, and the official benchmarks. Translated into 4 languages.
    </td>
  </tr>
</table>

## Open source

**Merged into [Hugging Face LeRobot](https://github.com/huggingface/lerobot/pulls?q=author%3Apgeedh)**

- [#4538](https://github.com/huggingface/lerobot/pull/4538): recorded datasets now persist across sequential eval batches
- [#5736](https://github.com/huggingface/lerobot/pull/5736): eval no longer creates empty datasets for envs that record no episode

In review: [provenance metadata for eval results](https://github.com/huggingface/lerobot/pull/4511).

<details>
<summary><b>More projects</b></summary>
<br/>

| Project | What it does |
|---|---|
| [**Open-ENPIRE-Gripper**](https://github.com/pgeedh/Open-ENPIRE-Gripper) | Open design of NVIDIA's ENPIRE compliant gripper, adapted to other robot arms (Robotiq Hand-E, OpenArm) |
| [**WorldLab Robotics Examples**](https://github.com/pgeedh/WorldLab-RoboticsExamples) | Photorealistic digital-twin environments for robot training, generated with World Labs |
| [**GemmaSense**](https://github.com/pgeedh/Gemma-Sense-Contextual_Model) | Hybrid edge-cloud vision-language system: on-device PaliGemma 2 escalating to Gemini when confidence drops |
| [**Reachy-Mini · Gemini + PersonaPlex**](https://github.com/pgeedh/Reachy-Mini-Gemini-PersonaPlex-Edition) | An empathetic desktop robot with Gemini vision, voice wake-words and 15+ physical expressions |
| [**UPenn Robotics Specialization**](https://github.com/pgeedh/RoboticsSpecialization-UPenn-AerialRobotics) | Aerial robotics, perception, estimation, planning and mobility coursework |

</details>

## Writing

Recent issues of [**Physical I/O**](https://pruthvigeedh.substack.com), my robotics newsletter:

- [Samsung's robotics lab head says factory robots need 99.99%, not 99%](https://pruthvigeedh.substack.com/p/samsungs-robotics-lab-head-says-factory)
- [CoRL week and how UMI devices are speeding up robot data collection](https://pruthvigeedh.substack.com/p/corl-week-and-how-umi-devices-are)
- [A robot watched one demo. Then a London lab raised $40M.](https://pruthvigeedh.substack.com/p/a-robot-watched-one-demo-then-a-london)

## Play

<div align="center">
  <a href="https://mujoco-playground-alpha.vercel.app"><img src="assets/play-humanoid.svg" width="100%" alt="Can you operate robots? Three missions: a nuclear leak with a Unitree G1 humanoid, a biohazard lab with two Franka arms, and a Mars sample return with a Husky rover. Click to play."/></a>
  <sub><a href="https://github.com/pgeedh/mujoco-playground">Source code</a></sub>
</div>

## Work with me

Research collaboration, talks and partnerships, or a mentoring call.

<div align="center">
  <a href="https://topmate.io/pruthvi_geedh/1217335?utm_source=public_profile&utm_campaign=pruthvi_geedh"><img src="https://img.shields.io/badge/BOOK_A_CALL-0A0A0A?style=for-the-badge&logo=googlemeet&logoColor=white" height="38" alt="Book a call"/></a>
  <a href="mailto:geedhpruthvi@gmail.com"><img src="https://img.shields.io/badge/EMAIL_ME-0A0A0A?style=for-the-badge&logo=gmail&logoColor=white" height="38" alt="Email me"/></a>
</div>
