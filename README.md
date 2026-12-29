# Brewster Smyers

I'm a mechanical engineering student at Bucknell (class of 2028). I design parts, simulate them and program the machines that cut them. I also direct AI coding agents, mostly Claude Code, to build the engineering software I want and can't buy, and I check what they make against hand calculations, published data and the CAD.

**[Portfolio](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/)** · **[Résumé](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/resume/)** · **[LinkedIn](https://www.linkedin.com/in/brewstersmyers/)**

## Things I've made

| | |
|---|---|
| <a href="https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/projects/ack-coaster-mold/"><img src="https://raw.githubusercontent.com/SmyersBW246/Brewster_Smyers-Engineering-Portfolio/main/public/images/coaster-mold-photo-top.webp" width="380" alt="Machined aluminum coaster mold"></a><br>**[Coaster injection mold](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/projects/ack-coaster-mold/)**<br>Cut in aluminum on a Haas mill from my own G-code. | <a href="https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/projects/micro-drone-chassis/"><img src="https://raw.githubusercontent.com/SmyersBW246/Brewster_Smyers-Engineering-Portfolio/main/public/images/drone-chassis-in-mold.webp" width="380" alt="Carbon drone chassis in its printed mold"></a><br>**[Micro-drone chassis](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/projects/micro-drone-chassis/)**<br>Chopped carbon, pressed in a 3-part mold I designed and printed. |
| <a href="https://smyersbw246.github.io/boom-nozzle/"><img src="https://raw.githubusercontent.com/SmyersBW246/boom-nozzle/main/portfolio/img/hero_mach_L_p100.png" width="380" alt="Simulated air speed in the Mach 1.7 nozzle"></a><br>**[Mach 1.7 air nozzle](https://github.com/SmyersBW246/boom-nozzle)**<br>Hand calculations, CAD, CFD, FEA and CNC programs, with a [simulator you can try](https://smyersbw246.github.io/boom-nozzle/). Not machined yet. | <a href="https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/projects/cam-tutor-fusion-addin/"><img src="https://raw.githubusercontent.com/SmyersBW246/Brewster_Smyers-Engineering-Portfolio/main/public/images/cam-tutor-5axis-toolpaths.webp" width="380" alt="Toolpaths planned by CAM Tutor from five directions"></a><br>**[CAM Tutor](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/projects/cam-tutor-fusion-addin/)**<br>A Fusion add-in that plans CNC toolpaths and cites a rule for every choice. 338 automated tests. |

## How I work with AI

I write the requirements and pick the trade-offs, and the agent writes most of the code. Then I try to prove it wrong.

- On the nozzle, Fusion said the CNC programs were fine. A script that replays the G-code against the CAD model found two faults that would have scrapped the parts, and both are fixed.
- In CAM Tutor, each tool, speed and depth cites a written rule, so I can check the reasoning along with the result.
- [Brewster's Desk](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/learning/desk/) is the dashboard I use every day. It pulls my classes, homework and email into one screen, and Claude writes my morning newspaper while ordinary code checks it and sends it.

## Tools

SolidWorks (CSWA), Mastercam, Fusion, Haas G-code, MATLAB, Python, Arduino, SU2, CalculiX, Claude Code, GitHub Actions
