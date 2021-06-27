# Final project
introduction video : https://drive.google.com/file/d/1SbkmvcyaiL1u960tA8HAd1YMFKix4-2i/view?usp=sharing

## Topic
3D- Maze Escape Game;

## Goal
The players try to escape from the maze while traced by ghost fire and leading a cluster of people;

## Challenge
Ghost fire will expand, people will auto-follow player;

## Implementation Plan
### Cp1:
3D Visualization (Unity Asset Store used) - the maze

### Cp2:
Kinematic Motion Control (Player moving by mouse click ,Followers & Fire tracing it)

### Cp3:
Dynamic Character Control (Fire Extinguisher, bullet rigidbody shoot)

## Milestone
6/2 : Prototype Framework; Player Setup;

6/10 : Fire Effects & Follower Buildup;

6/11 : Water Buff & Gate Detection;

6/12 : Skybox & Music;

6/13 : GUI & WebGL Buildup;

6/19: Updates

***


# Project Report

## Environment Setup
### Hierarchy
Static: Office Maze, Gate, Trigger ball, GUI dashboard;

Kinematic: Player, Follower1, Follower2, Water, GhostFire1, GhostFire2;

Dynamic: Fire Extinguisher, Bullet;


### Scenes
using package downloaded from Enscape Asset Store
![01](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/package%201.png)
using prefab to create an office maze
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.05.18.png)
win the game by finding this shining gate!
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.08.19.png)


### Effect
Fire
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/Fire.png)
Water

![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/Water.png)
Background Music
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.08.59.png)

### Game
Player
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/Player.png)
Player Camera
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.09.17.png)
2 Followers
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/Followers.png)
2 Ghost Fire
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/GhostFire.png)
water particle system
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%881.10.01.png)

### Code
Followers
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.42.58.png)
Free Camera
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.03.png)

![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.18.png)
Ghost
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.32.png)
Player Control
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.38.png)
Water

![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.45.png)
Player
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.43.48.png)
Tracing camera
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-17%20%E4%B8%8A%E5%8D%8812.44.00.png)

## Work Division
 En-Hui: Game set up and code building;

 Chia-Pei: Office Maze & report;

 Shih: Demo game & Implementation plan;

## After demo updates

### Scene Update
Start from the middle, add 1 more exit (total 2 exits)
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-27%20%E4%B8%8A%E5%8D%8811.26.39.png)

### Game Description Page (Keypress: Space)
End Game (Keypress: Q)
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-27%20%E4%B8%8A%E5%8D%8810.53.19.png)

### Charactor Feature Page (Keypress: Space + Z)
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-27%20%E4%B8%8A%E5%8D%8810.56.25.png)

### Free Camera Update
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-27%20%E4%B8%8A%E5%8D%8811.04.16.png)

### Control Center
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-27%20%E4%B8%8A%E5%8D%8811.04.52.png)

Switching camera from players
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-27%20%E4%B8%8A%E5%8D%8811.05.13.png)

### Dashboard Control
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-27%20%E4%B8%8A%E5%8D%8811.05.21.png)

Updates Code
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-27%20%E4%B8%8A%E5%8D%8811.05.32.png)

### Bullet Bloom
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-27%20%E4%B8%8A%E5%8D%8811.06.09.png)

### New Charactor: Extinguisher
Find the orange ball to activate extinguisher
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-27%20%E4%B8%8A%E5%8D%8811.22.42.png)
Code
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-27%20%E4%B8%8A%E5%8D%8811.22.23.png)
Destroy the fire!
![](https://github.com/vm6ru8qo4/Final-Project/blob/Peggy/Wiki%20pics/%E6%88%AA%E5%9C%96%202021-06-27%20%E4%B8%8A%E5%8D%8811.20.40.png)


Thank you for your playing!