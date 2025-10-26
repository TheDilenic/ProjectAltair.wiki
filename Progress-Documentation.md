<br/><br/><br/>
Setting up for the next steps [ 26/10/25 ]
----------------------------------

After a few months of no progress due to school and other stuff.
I'm recontinuing this project on a weekly basis.

I reduced the wiki images sizes to get myself to start the project again.

Below is the electrical plan I drew out for the robot.
<img src="https://github.com/user-attachments/assets/758a6878-182f-4182-9d3c-9592f3992e87" alt="L-Bracket" height="400" width="550"/>


<br/><br/><br/>
Starting construction on robot frame [ 24/07/25 ]
----------------------------------


Printed remaining L bracket and it's parts


<img src="https://github.com/user-attachments/assets/15ae0416-4dc4-48ba-9779-f2549311c43f" alt="L-Bracket" height="400" width="500"/>

Screwed nuts onto the motors

<img src="https://github.com/user-attachments/assets/08317991-b2b8-480f-9e6f-87e14ebaf0d6" alt="omni*basic" height="400" width="500"/>

Looked for wheel attachment method
I was planning to make/buy wheel hubs to attach to 3d printed wheels

Until I remembered I have spare wheels from worldskills and roboclash

So I have 2 wheel variants now
Omni-wheel and a basic wheel


<img src="https://github.com/user-attachments/assets/ed282ef0-fbc5-48f8-9d6b-ce567b9bda3e" alt="omni*basic" height="400" width="500"/>

Then my caster wheel arrived and it's way shorter than the basic wheel.


<img src="https://github.com/user-attachments/assets/c1e0bfeb-04cf-4790-a11b-6f874ad90d55" alt="caster*basic" height="400" width="500"/>


The sizes are different so the method of attaching caster wheels needs to account for it



<img src="https://github.com/user-attachments/assets/2086af64-cf38-4a9a-8141-48750292ae8c" alt="caster" height="400" width="500"/>


I then drilled and melted some holes into the frame to allow the zip ties and wiring to go through


<img src="https://github.com/user-attachments/assets/ae1137ea-8ac1-44b9-8fd5-466bf60aea5f" alt="hole drilling" height="400" width="500"/>




I was about to 3d print height adjustments when my dad suggested to use bolts and nuts for an easier height adjustment mechanism.

So I assembled the frame halfway.


<img src="https://github.com/user-attachments/assets/ea093fc1-f5dd-45a3-a817-c96259f6f2a0" alt="frame assembly" height="400" width="500"/>



I will focus on electrical and software components again next.







<br/><br/><br/>
3D Printing Day [ 23/7/25 ]
----------------------------------

At first, I tried to print an adjusted version of the L-Bracket but the 3D printer kept misprinting the entire time.

Print Offsets and the X-Axis gantry being unable to move, I troubleshooted the problem the entire day.

Unless I found that the ends of the belt were stopping the print head from moving.

<img src="https://github.com/user-attachments/assets/429242b8-ecc7-48a9-913a-e1a814d3d680" alt="belt_error" height="400" width="400" />


So I adjusted it so that it shouldn't interrupt printing anytime soon.
<br/>

Then I added a gap at the bottom of the L-Bracket to make it easier to see whether the screws are going in.

<img src="https://github.com/user-attachments/assets/af85c9da-4d5e-486d-83a0-12c8b4d3c141" alt="bracket_gap" height="400" width="400" />



And the counterbore holes are there so that the screws will fit in nicer.

<img src="https://github.com/user-attachments/assets/e0b3fb5c-8797-40ae-adc6-453e8ced95a6" alt="bracket_fits" height="400" width="400" />


I attached all the pieces to test out on the motor and they all fit somewhat nicely.

P.S I also ordered a couple of caster wheels to put on the robot frame.


<br/><br/><br/>
RPLidar Testing [ 22/7/25 ]
----------------------------------

Testing using a simple circuit. The LIDAR spins but white smoke comes out of both power supply and the lidar.

Hope the Lidar isn't damaged now. There might be too much current or voltage supplied. Will need to check.

> [!CAUTION]
> Do not overload electronics over its intended voltage/current capacity. Check before powering it.

RPLidar Specifications:
* Model: A1M8-R5
* Voltage: 5V
* Current: 100mA
Lidar Documentation Site: https://www.slamtec.com/en/Support#rplidar-a-series


I went on to design the basic frame of my robot.

Using this as my base frame. I will upgrade to an aluminium frame or another custom plastic frame but this will do for now.

<img width="457" height="210" alt="Screenshot 2025-07-22 150702" src="https://github.com/user-attachments/assets/9fef2b95-e5a7-41b5-9b0a-d82e92ab9228" />

From: http://nciind.com/products/647-6712
<br/>

<img width="621" height="339" alt="frame v1" src="https://github.com/user-attachments/assets/71e0c2c6-b76c-4e4d-8b2d-579f2e61a758" />

Made a simple CAD draft of the robot. Wheel mounting and electronics will be put later after finalising.

I still need to find a wheel size of around 100mm-130mm in diameter and a reliable method to mount.

I also need auxiliary(caster) wheels to help balance the robot.

A 100mm wheel will result in a 82mm distance from the ground to the bottom of the robot. Any caster wheels to be added will need to be within that size range and may need washers to adjust the height.


I retested the Lidar, this time powered by USB cable(provides 5V), and connected another wire to the MTR CTRL terminal.
It works now.(Spins at least)

https://github.com/user-attachments/assets/6b0384b9-f700-470d-93e6-397e1e7ff0e6

Next up, we need to test whether its able to receive Lidar Sensor signals & data.



Then I printed the motor L-Bracket to test size specifications and the hole are smaller then what I had designed.\
I assume it must be a printer calibration error so I'll increase the hole sizes in CAD to counter it.

<img src="https://github.com/user-attachments/assets/4c9a6245-63ca-4a38-90fc-a1a7a3c45d40" alt="bracket_testing" height="400" width="400" />




<br/><br/><br/>
Motor Custom L-Bracket Design (v1)  [ 21/7/25 ]
----------------------------------

Used SolidWorks. No interference was detected.

<img width="382" height="300" alt="normal L_Bracket_v1 with motor" src="https://github.com/user-attachments/assets/30b0ffb1-9aeb-4085-beeb-5800d9833a9c" /> <img width="440" height="300" alt="L_Bracket_v1" src="https://github.com/user-attachments/assets/f6af8b9f-96eb-449d-bdb0-65e2fea7caf2" />

L-Bracket w/ motor and w/o motor.

<br/>

<img width="1000" height="385" alt="asdf" src="https://github.com/user-attachments/assets/512d6280-02d7-48e5-bb18-974d6c8610a3" />

Also made a split version to reduce printing time.

<br/><br/><br/>
Gazebo Robot Simulation   [ 19/7/25 ]
----------------------------------
Gazebo works :D.

The model colours is still there so I don't think I need to add references and link it to Gazebo.

Right now I can't control the robot using teleop. 
Trying to fix it by updating to new ROS/Gazebo format.

<img width="451" height="176" alt="Screenshot 2025-07-19 144530" src="https://github.com/user-attachments/assets/d2fac31f-5181-48ac-b8df-16e5943cc705" />


But adding this causes a new problem.

<img width="813" height="87" alt="Screenshot 2025-07-19 144326" src="https://github.com/user-attachments/assets/d66bb367-14e5-46da-8671-4677da8aac99" />

The problem was incorrect yaml syntax.\
I changed the indentation in `gz_bridge.yaml` file to spaces instead of tabs and added `-` to the top row of every new topic.\
So that's fixed now.

<br/>
Had a brief problem where the robot would fall through the ground, because there was none.

So I set the world creation to the default world, which had a ground plane already set.

<br/>
I still can't control the robot using `teleop_twist_keyboard`.

My keyboard inputs are recognised and the `/cmd_vel` output is read.

But it doesn't transfer over to gazebo for some reason.

<img width="93" height="141" alt="Screenshot 2025-07-19 173004" src="https://github.com/user-attachments/assets/a0a2cbe2-f6fd-42c6-af82-4c01e764dd8e" />


So the problem was that I put `/diff_cont/cmd_vel_unstamped` as a ROS topic name in my files, but there's nothing in the code which links to it.

That's why the robot couldn't move, its because `/cmd_vel` was being sent to a non-existant file.

Thanks to this code `ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r cmd_vel:=/diff_cont/cmd_vel_unstamped`, which remapped the topic,

that I realised that I just had to change the original topic in `gz_bridge.yaml` to `cmd_vel` so it'll match.

Code Source: https://www.reddit.com/r/ROS/comments/19dcfk8/robot_doesnt_move_using_teleop_twist_keyboard/

<br/>
Now at least I can move the robot now.

<video src="https://github.com/user-attachments/assets/f23fa3ff-6766-43f6-84c5-ffcbaa4b6b96" width="600" height="385" alt="asdf"/>


<br/>
Removed friction from caster wheel

https://github.com/user-attachments/assets/a4c78563-6fc2-401b-b04b-624cdc4de04d

<br/>
RViz Odom and Gazebo simultaneous run. RViz view can be used for real-life robots too.


https://github.com/user-attachments/assets/363e1828-0440-483d-a88d-36780fbad62f



<br/>
Finished 3/23 of 'Building a mobile robot' playlist by Articulated Robotics.






<br/><br/><br/>
Brand new problems & fixes   [ 18/7/25 ]
----------------------------------
Installed a new VM with Ubuntu 22.04, however, there was a new problem.

<img width="619" height="57" alt="Screenshot 2025-07-18 130307" src="https://github.com/user-attachments/assets/be30c6ba-cff2-4675-ad7e-166029dfdafc" />

Now I'm trying to find a solution for this.

<img width="497" height="260" alt="Screenshot 2025-07-18 130547" src="https://github.com/user-attachments/assets/2333b830-4abf-4fa0-925f-bb649004ceb9" />

Here was the solution. @https://stackoverflow.com/questions/47806576/username-is-not-in-the-sudoers-file-this-incident-will-be-reported

Since I changed Ubuntu versions, I had to switch to install Ros Humble instead. This meant I might have to change the gazebo version too.
* ROS-Humble-Hawkbills : https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html
* Gazebo-Fortress : https://gazebosim.org/docs/fortress/install_ubuntu/#binary-installation-on-ubuntu

`sudo apt install ros-humble-gazebo-ros-pkgs` THIS NOW WORKS. FINALLLLYYYY.

New SSH keys are required to link new devices/platforms to my github SSH.

Also remember to add `sudo apt install ros-humble-xacro ros-humble-joint-state-publisher-gui`

<br/>

<img width="727" height="218" alt="Screenshot 2025-07-18 141114" src="https://github.com/user-attachments/assets/c8819567-4821-4392-874a-7d4693a867ac" />

I don't even know now. Changing the project name didn't fix it

<img width="479" height="51" alt="Screenshot 2025-07-18 142820" src="https://github.com/user-attachments/assets/6d3c794d-9e2a-47c2-9b4e-81b6e8ee6f2d" />

The problem was a spelling mistake. ._.

Remember to add `echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc` so I don't have to keep typing it everytime.

Now I can't open Gazebo for some reason. <-- Very big problem
<br/>

Turns out, I could've used Ubuntu 24.04, ROS Jazzy and Gazebo Harmonic this whole time. I just had to watch this:
-https://www.youtube.com/watch?v=fH4gkIFZ6W8&list=PLunhqkrRNRhYAffV8JDiFOatQXuU-NnxT&index=23&ab_channel=ArticulatedRobotics

I can't believe I didn't see this sooner. 
So basically, previously I was trying to use ROS Humble/Jazzy to connect to Old Gaze ('Classic Gazebo') which was supposed to connect to the new Ignition Gazebo. 
The mismatch of versions was the cause of my problems which I fortunately am able to fix quite quickly.

So I switched back to the previous Ubuntu 24.04 VM and my ROS-Gazebo connection finally works.

<img width="605" height="333" alt="gazebo finally works" src="https://github.com/user-attachments/assets/9c621248-43ed-40a9-90d2-591bbf031792" />


Now I can start on furthering my progress.


<br/><br/><br/>
Having a hard time installing Gazebo   [ 17/7/25 ]
----------------------------------
I don't know which kind of Gazebo I should be running because the code in the tutorial doesn't work so I'm just using Gazebo Harmonic now but I don't know how to continue.

So entering `sudo apt install ros-jazzy-gazebo-ros-pkgs` results in this error message.
<img width="802" height="133" alt="Screenshot 2025-07-17 213446" src="https://github.com/user-attachments/assets/28b61a74-a1d7-49f7-babb-774cba4285b0" />

\
On another note, this helped me upgrade stuff that wasn't upgraded by `sudo apt upgrade`.

https://askubuntu.com/questions/1181852/why-are-upgradable-packages-not-upgraded 

Using `sudo apt-get install --only-upgrade <packagename>` let me upgrade the unupgradable.
<br/><br/>

I might have to try making another/reinstalling the VM and downgrade to Ubuntu 22.04 to see if its easier.
* Ubuntu 22.04.5 : https://releases.ubuntu.com/22.04/?_ga=2.149898549.2084151835.1707729318-1126754318.1683186906&_gl=1*iyr0kj*_gcl_au*MTM1NjQ3MDIxNC4xNzUyNjc1MjIw

<br/><br/><br/>
Installed ROS and VM   [ 17/7/25 ]
----------------------------------
I just installed them and it was confusing?? i guess but it worked out in the end.

Ubuntu, ROS and Gazebo version have to be compatible or else it won't work.

Here are the links for the software I'm using:

* Virtual Machine-VirtualBox : https://www.virtualbox.org/wiki/Downloads
* Ubuntu ISO-24.04 : https://ubuntu.com/download/desktop
* ROS-Jazzy-Jalico : https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html
* Gazebo-Harmonic : https://gazebosim.org/docs/harmonic/install_ubuntu/

And here are links to the youtube playlists I will be following for the base project:
* https://youtube.com/playlist?list=PLunhqkrRNRhYYCaSTVP-qJnyUPkTxJnBt&si=oR5cmzvMc9ueBl5a
* https://youtube.com/playlist?list=PLunhqkrRNRhYAffV8JDiFOatQXuU-NnxT&si=8aBlCc5LeR4m0m-6

Additional Sites:
* https://github.com/sutd-robotics/virtualbox-ubuntu-ros?tab=readme-ov-file
* https://www.youtube.com/watch?v=s6KTbytdNgs&t=66s&ab_channel=CameronMcKenzie - To configure GitHub SSH

<br/>
Finished 2/23 of 'Building a mobile robot' playlist by Articulated Robotics.

<img width="600" height="300" alt="Screenshot 2025-07-18 235308" src="https://github.com/user-attachments/assets/68e6ff61-aca7-49a3-8046-2c038b65467e" />


A working basic model on RViz2 with simple wheel control.

<br/><br/><br/>
Concept Design [ Earlier half of 2025 ]
----------------------------------
<img src="https://github.com/user-attachments/assets/bedf7570-251a-4fb9-aafa-b51f87876897" alt="concept" height="400" width="700"/>


Simple wheel placement. Differential Drive Robot with 4 auxiliary wheels
<br/><br/>

<img src="https://github.com/user-attachments/assets/72edfa04-a3a8-46bb-b01f-2b0b1f718ac8" alt="wheel plan" height="400" width="400"/>


Layering plan. Each layer would hold specific components with general storage at the top layers. No fixed height yet.
<br/><br/>

<img src="https://github.com/user-attachments/assets/1e7089c7-8036-414a-a0d2-86ee3c26b7cf" alt="layering plan" height="400" width="550"/>


Simplified To-Do Plan.
<br/><br/>


<img src="https://github.com/user-attachments/assets/7027fce7-36da-4630-8fc9-9e6611a2b69d" alt="old to-do plan" height="400" width="550"/>

Door measurements to gauge maximum robot size.
<br/><br/>


<img src="https://github.com/user-attachments/assets/de38654f-2387-4da5-b8ac-d62330c1f8f0" alt="door" height="400" width="550"/>


Current problems I'm facing at this point in time.
<br/><br/>