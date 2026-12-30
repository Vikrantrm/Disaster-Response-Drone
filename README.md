Disaster Response Drone for Remote Areas
We built a Pixhawk quadcopter to explore how relief teams could send a first-aid kit or a handheld radio across a flooded road. This was our team project for the Diploma in Electronics and Communication Engineering at K. L. Nagaswamy Memorial Polytechnic College, Madurai.
Watch the drone demo on YouTube · Build photos · Project report · Cost breakdown
Payload bay fitted
Outdoor flight test


Flight test · 7 April 2026 — We demonstrated takeoff and a low hover under radio control. We flew without the payload bay. Carrying capacity and delivery range still need testing.
Problem statement
When a bridge washes out, a rescue team may be able to see the people who need help but face a long detour to reach them. We wanted to see whether a small aircraft could cover that last stretch.
Proposed solution
We mounted the Pixhawk 2.4.8 above the centre plate and fitted a 3D-printed payload bay underneath. The bay sits between the landing legs. A side opening lets us load a small package without moving the electronics.
System workflow
�
The pilot moves the sticks on a RadioLink T8FB. The R8EF receiver sends throttle, roll, pitch and yaw commands to the flight controller.
The Pixhawk compares the commands with motion measured by its gyroscope and accelerometer. The GPS and compass provide position and heading.
Four electronic speed controllers (ESCs) drive the motors. To move forward, for example, the controller briefly increases thrust at the rear so the drone tilts forward.
Key components
Subsystem
Hardware or software
Flight controller
Pixhawk 2.4.8
Radio control
RadioLink T8FB transmitter and R8EF receiver
Navigation
u-blox NEO-7M GPS module and compass
Propulsion
Four brushless DC motors, four ESCs and four two-blade propellers
Power
4-cell, 14.8 V, 10,000 mAh battery pack shown in the build photos
Airframe
Quadcopter frame, landing legs and a 3D-printed payload bay
Configuration
Mission Planner
Project cost
The report lists ₹13,100 for hardware and ₹1,000 for printing and binding six copies, bringing the total to ₹14,100. See the itemised costs or page 48 of the report.
Applications and future work
For relief teams, two potential uses are carrying small supplies and checking whether a road is passable. Our next test would compare hover time and stability with the bay empty and with a known load. Future additions include a camera for route inspection and GPS waypoint navigation.
Team members
Karnan M
Niranjan Balaji V A
Sudharshanan S
Vikrant R M
Project guide — Mrs. R. M. Shanthi, Assistant Head of Department, ECE
 College — K. L. Nagaswamy Memorial Polytechnic College, Madurai
 Academic year — 2025–2026
Thanks to our guide and the ECE department for supporting the build and tests.
See our earlier Voice-Controlled Car Robot project
