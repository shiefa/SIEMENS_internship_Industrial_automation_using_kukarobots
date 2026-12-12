# Automated Industrial Layout Marking using KUKA KR6 R700 sixx

Simulation of a multi-color robotic layout marking system built in KUKA Sim Pro 3.0.3. The robot picks Yellow, Red and Blue pen tools from a magazine, paints predefined layout patterns, returns each tool, and also handles a cube and paints a shield workpiece with an External TCP.

Built during the Summer Internship 2026 on Industrial Robotics at the Siemens Centre of Excellence (SCoE-MIT), MIT Campus, Anna University, Chennai.

## What was built
- KUKA KR6 R700 sixx robot with 5 tool definitions (gripper, 3 pens, External TCP) and 5 base frames
- Job Map program with 17 SUB routines (take, paint and file for each color, plus cube and shield handling)
- Digital I/O based gripper and sensor control (WAIT FOR conditions, OUT signals)
- PTP and LIN motion with 103 target points; External TCP painting with Trace ON/OFF
- Simulation validated end to end with no collisions detected

## Files
- `SIEMENS_INTERN_PROJECT.pdf`: full project report

## Tools
KUKA Sim Pro 3.0.3, KUKA Job Map programming

## Team
Al Ameera Shiefa S, Iswarya T R, Sakthi Subramaniam K
