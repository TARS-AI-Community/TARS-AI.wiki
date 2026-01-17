Welcome to the TARS-AI Wiki! This Wiki provides detailed information about TARS-AI project, a recreation of the TARS robot from Interstellar, featuring AI capabilities and servo-drive movement.

## Introduction
TARS-AI is a project aimed at recreating the TARS robot from the movie Interstellar. This project includes AI functionalities and servo-driven movements, making it a fascinating intersection of robotics and artificial intelligence.

<p align="center"><a href="https://github.com/pyrater/TARS-AI"><img width=50% alt="" src="/media/tars-ai.png" /></a></p>

## Getting Started
To get started with the TARS-AI project, please refer to the following pages referencing the version you want to build:
Versions represent a major overhaul of the Hardware and Software and are technically not compatible between each others. Reference the same branch name for the correct code to use. 

It is recommended to use the current version to avoid potential issues.

* [V1 | - **Archived** - First version, Using TPU for the joints](./V1-‐-Archived)
* [V2 | - **Archived** - Working arms, Improved UI](./V2-‐-Archived)
* [V3 | - **Current** - Still in BETA, some adjustments might be made. Easier To build, Each leg is independant](./V3-‐-BETA)

## V3 Updates over V2

**:wrench: Hardware**

- Added an extra servo in the torso, allowing each leg to lift independently. This enables more movement possibilities and provides more lifting force, which is important since the arms version is heavier.
- No Soldering (unless you make your own usb cable or use an INA260)
- Smaller battery, but still around 3 hours of continuous runtime with the screen on.
- Added support for a dual-screen option, using lower-resolution displays for a cheaper overall cost.
- Switched to a USB sound card (no drivers required). Microphones now point directly outside the case, resulting in much better audio capture.
- Redesigned upper legs — routing wires to the legs is now much easier.
- Only one screw type is required now (M3). All other screws are included with the components and used directly in the project.
- Print-in-place TARS logo, plus a cutout version for those who want to add accents to the build. (More versions coming: CASE, KIPP, PLEX, etc.)
- New electronics support that holds all electronics except the PCA9685 servo controller. This modular design allows you to remove all electronics by undoing just 4 screws, without disassembling the entire robot.
- Footpads now simply slide onto the legs.
- Larger speakers provide significantly improved audio output.
- Improved ventilation.
- Parts redesigned to use the servo horns included with the servos, making each joint stronger.
- Suspension system removed entirely — less hardware to buy, cut, or modify.
- Designed with assembly in mind: easier wiring, better cable management, and more internal space.
- USB, HDMI, and SD card ports remain accessible — no need to disassemble the robot for access.
- Added a base so you can work on the robot without it tipping over (very useful when adjusting servos).
- Thanks to the modular design, it's easy to swap components — for example, replacing the Raspberry Pi with an ESP32.
- Overall project cost has been reduced.

**:computer: Software**

- Completely redesigned UI — uses less CPU and looks much closer to the interfaces seen in the movie.
  - New waveform visualization for microphone input
  - Scrollable terminal
  - Conversation history stored in memory
  - Battery level indicator
  - Animated background that reacts to the conversation
  - Shutdown button (exit the program or shut down the Raspberry Pi)
  - Optional camera display
- Redesigned OpenAI integration — reduced from two API calls to a single call that handles both replies and function execution.
- TARS can now navigate to any webpage and open it directly in a built-in browser.
- Optional INA260 battery sensor support: if battery voltage gets too low, the Raspberry Pi shuts down automatically to protect both the Pi and the battery, improving battery lifespan.
- Added a fully in-house custom wake-word system — you can train and use any wake word you want.
- Two movement modes: fast and slow.
- Automatic airflow protection — if the CPU gets too hot, TARS will reposition itself to improve cooling.
- Improved function system, allowing complex AI responses to trigger multiple actions in a single call.
- Multi-language support (using OpenAI for STT).
- Fully automated installation — only a few terminal commands are needed to install everything.
- New servo installation and calibration tool, with both terminal and GUI interfaces. Servos are now nearly plug-and-play, with an easy offset system for precise tuning.
- New camera detection framework — currently supports face detection, with more features planned.
- WebUI now includes separate control sections for Legs and Arms. Arm controls respect mechanical limits, preventing impossible or damaging movements.
- Supports Spotify Connect, allowing TARS to function as a wireless speaker.
- Improved Persona control system with better performance when settings are changed.
- Movement system updated to support both No-Arms and Arms versions. Since weight distribution differs, switching modes ensures seamless behavior.
- Improved walking stability with better overall movement logic.
- Screensavers (not released yet) — activate after inactivity to reduce CPU usage while keeping the wake word active.
- Automatic idle movements (not released yet) — when enabled, TARS will occasionally perform subtle movements (posing, balancing, etc.) while staying in place.
- More to come!

## Community and Support
Join our community on Discord to discuss the project, ask questions, and get support from other TARS-AI enthusiasts.

## License
This project is licensed under the [CC-BY-NU License](./LICENSE).

## Additional Resources
Inspirations + Credits to:
- [@charliediaz](https://www.hackster.io/charlesdiaz/how-to-build-your-own-replica-of-tars-from-interstellar-224833)
- [@gptars](https://www.youtube.com/@gptars)
- [@poboisvert](https://github.com/poboisvert/GPTARS_Interstellar)
- [@Expl0dingCat](https://github.com/Expl0dingCat/Ame) 
- [@pyrater](https://github.com/pyrater)
- [@alexW](https://github.com/alexander-wang03)
- [@latisha](https://github.com/latishab)
- [@atomikspace](https://github.com/atomikspace)

## Attribution
### TARS Project Attribution Guidelines
As we continue to build and expand upon the TARS project, below are the guidelines for attribution and best practices when sharing or publishing work related to the TARS project:

#### General Attribution
- Clearly state that this project is based on the character TARS from the film *Interstellar*.
- When referencing or sharing the CAD designs:
  - Include a statement like: “Based on the mechanical puppet designs by Christopher Nolan, Nathan Crowley, and the production team who originally brought TARS to life—miniaturized CAD by Charlie Diaz, with additional modifications by the TARS-AI Community.”

#### Specific Guidelines for CAD and Scripts
- The original CAD files and scripts are provided by Charlie Diaz. If you modify or extend these, ensure to:
  - Credit Charlie Diaz as the original creator of the CAD files.
  - Clearly specify your contributions or modifications.

#### Usage of TARS’ Voice and Personality
  - “This project includes AI-generated elements inspired by Bill Irwin’s portrayal of TARS in the film *Interstellar*.”

#### Sharing Content Online
- When publishing content (e.g., YouTube videos, blog posts, or repository updates):
  - Attribute the original film’s production team and Charlie Diaz where applicable.
  - Include a disclaimer noting that this project is a fan-made initiative.

#### Legal Considerations
- Monetization is strictly prohibited.

#### Community Contribution
- Encourage contributors to follow these attribution guidelines when making modifications or additions to the project.
- Foster an open and respectful community by maintaining transparency in crediting the work of all contributors.

These guidelines ensure that the TARS project respects the intellectual property of the original creators while fostering a collaborative and innovative community. Let’s work together to keep this project thriving and inspiring!


## Media
<p align="center">
    <a href="https://discord.gg/AmE2Gv9EUt">
      <img alt="Discord Invitation Link" src="https://img.shields.io/discord/1311295890182508605" align="center" />
    </a>
    <a href="https://www.youtube.com/@TARS-AI.py.youtube">
        <img src="https://img.shields.io/badge/YouTube-red?style=flat-square&logo=youtube&logoColor=white" alt="YouTube" align="center" />
    </a>
    <a href="https://www.instagram.com/tars_ai.py">
        <img src="https://img.shields.io/badge/Instagram-purple?style=flat-square&logo=instagram&logoColor=white" alt="Instagram" align="center" />
    </a>
    <a href="https://www.tiktok.com/@tars.ai.py">
        <img src="https://img.shields.io/badge/TikTok-black?style=flat-square&logo=tiktok&logoColor=white" alt="TikTok" align="center" />   
    </a>
</p>




