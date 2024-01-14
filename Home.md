# Welcome to the project_ad_caelos wiki!

This project is **very** aspirational! The goal of this project is to make a more open source and usable aerospace toolbox. This project will go hand in hand with _replicatior_. Much more documentation to come but this is just an outline of what I hope will be on this github page at some point. I studied controls in university and this is a passion project. I have invited some friends to work on it with me. Note that these notes are my own and thus subject to all sorts of possible errors as _to err is human._
-jsr2022


# Dynamics Simulation
* Dynamics simulation include two major components. Simulating physical phenomena impacting the flight vehicle and the vehicle's response to that phenomena. 
* This simulation is going to start with Newtonian forces and moments and will assume rigid body dynamics.
* when building this simulation, it is important to try to separate it into two main parts: stuff that won't be on the final vehicle and logic that will in one way or another, end up on the final vehicle.

## 6 degree of freedom simulation (6-dof)
* this covers all aspects of vehicle motion (movement in 3 dimensional space and about each major vehicle axis)

## 3-dof
* just looks at translational movement (3 dimensional space)
### Smart 3-dof
* look known vehicle properties to determine the required angular rates needed to achieve translational movements
* these properties can come in the form of time constants 
* this prevents the vehicle from making _mostly_ physically impossible changes in motion
### Dumb 3-dof
* this model just looks at translational movement with no constraints with regard to rotation
* Most OTIS (NASA Optimal Trajectory analysis by Implicit Simulation) are in this space


Control Systems


Guidance Algorithms