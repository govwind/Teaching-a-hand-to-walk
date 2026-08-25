# Teaching-a-hand-to-walk (Ongoing)
The purpose of this project is to make a humanoid hand walk on its own autonomusly without any body inspired by the [Thing](https://en.wikipedia.org/wiki/Thing_(The_Addams_Family)) in the Netflix series wednesday. The humanoid hand was purpose built for this application [designed and made by me](https://github.com/govwind/Humanoid-Hand-Mark-I).

![Thing hand](https://upload.wikimedia.org/wikipedia/en/d/d0/Thing_%28The_Addams_Family%29.gif)

## Writeup

### Approach

While there are multiple approaches to try to solve this problem such as Central Pattern Generators (CPGs), Finite State Machines (FSMs), and model-based control, these methods can become complex to design and tune, and may have limited adaptability to new environments or hardware changes. Instead, we will use a reinforcement learning approach, training a model in simulation. The goal is to learn walking behavior that can generalize to different terrains and can be retrained more easily if the robot's hardware changes in the future.

### Stack Selection

The two most widely used simulators for RL-based robotics are Nvidia Isaac Sim and Google Deepmind's Mujoco. While both are highly capable, Isaac Sim works only on Nvidia RTX gpus. Since I do not have access to an Nvidia gpu, Mujoco is the only choice. It also has native support for Apple silicon, making it well suited to my development environment

### Initial Attempts
#### First training run
<img width="800" height="800" alt="pentapod_parallel" src="[https://github.com/user-attachments/assets/0422c553-2d44-4a8a-a36c-2a9bc764a54f](https://raw.githubusercontent.com/govwind/Teaching-a-hand-to-walk/main/first_run.gif)" />
