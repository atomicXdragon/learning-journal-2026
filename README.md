# My Learning Journal

## 27 10 2026

From the beginning, I decided on a Pinball Machine Game to design and develop since it was both made of fairly understandable components, and was conceptually something I was really interested in personally.

Work began on the flipper (Paddle3D) component first (Unity project created.) I plan on working on the flippers, Bumper/Kicker/Slingshot, Plunger and Point Tracker components next in no particular order.

## 24 11 2026

After being delayed significantly by various obligations and illness, I'm properly beginning work on my project. For the first component, since I require the background and a ball to work alongside/test with, I will package them alongside the Pinball component. I will be following this specific "Pinball" tutorial for Unity (https://youtu.be/0gzakhQgptI) for the most part, before splitting apart from it as I have to design the project as multiple "component" projects.

I began with spawning some primitives to make the wall behind the flippers, as well as the floor below the machine. When creating the ball, I applied a rigidbody component for physics, and increased the overall gravity in the project for more accurate ball movement. I kept making simple assets to shape out the pinball "stage" until I got to the flippers. After which I decided to take a break since I knew configuring the rotation might take me a long while.

After some time, I decided to remove the placeholder design for the flippers and replace them with a free 3D asset. I opened it in blender to export into a Unity-accepted form. This is the link to the obtained model:

https://sketchfab.com/3d-models/pinball-flipper-bfc7207696b54d9d8f2a7a92676cf9db

## 1 12 2026

Resuming my work, I began work on rotating the flippers on the stage. This was done through having the Hinge Joint component alongside some scripting and the inputActions component which allowed me to bind the rotation of the flippers to a key.

-- Collider trouble --

I had significant troubles due to an issue with the mesh collider of the flipper not responding to the ball. Switching to a box collider restored collision, but broke the rotation from the hinge joint.

This left me quite puzzled for a few hours, and after consulting Paul and combing the internet, I eventually learned I could superimpose a child object over the flipper with a simpler collider, have that collide with the ball and make it invisible, giving the illusion of the flipper colliding. After applying some layer tags to both the Ball and the capsule collider child object, and altering layer collision properties in the physics settings in the project, I was able to have a seamless appearance of the flippers hitting the ball.

For the most part, this concludes my work on the first component, as I move on to the next which will be the Bumper/Kicker/Slingshot. I will attempt to label them with tags pre-emptively to make future scripting for mechanics such as points easier.

## 08 12 2026

Previously I had thought I had completed the first component. This was incorrect, as I had forgotten to reset the ball positioning to the Plunger area once it fell past the flippers. The beginning of the class was spent correcting this before pushing it to the Github project. However, after adding this feature, I decided to texture all the visible objects to make this component feel more complete before moving on to Component 2.

For the next component, I made the spring out of a basic cylinder shape which applied upward force to an object inside an additional box collider when space is pressed. I used the "Ball" tag to ensure only the ball's rigidbody is affected by the force. I had great difficulty trying to figure out how to successfully launch the ball, requiring me to use ChatGPT to help generate code for the Spring object. After having it explain how it was able to get it to work (making use of a player input, without the PlayerInputs component), I was able to move on to dealing with properly setting up the box collider for detecting the ball.

While working on this, I decided to begin the "Complete" project to test importing packages pre-emptively. After importing both the stage and the Spring, and minorly adjusting the scale, Both the original stage and the Spring component were both in the same project with next to no conflicts or errors.

-- Tagging issue --

After significant time troubleshooting and attempting to understand why my Ball was not launching. I realised that I had only tagged the ball with a "layer" and not a "Tag", requiring me to apply a new tag to it. Afterward, I realised my script was launching the ball towards the wall and clipping past it, requiring me to both alter the code, and place a respawn collider behind the stage as an additional failsafe. I also had to adjust the scaling of the walls and flippers to avoid both clipping and falling between cracks. The colliders for the flippers were changed from cylinders to boxes for this very reason.

The next component I designed was the Points tracker/UI. This will be altered by the final component created after this, which will give the player points upon contact. I started by creating a Canvas to impose the UI elements onto. Within that, I created a panel which is tied to the corner of the screen and scales dynamically with the resolution. After making that, I placed my actual text for the score within the panel and gave it a gradient. This will be altered by an external script which updates the score based on the 4th component. This script is going to be placed in an additional empty object called "ScoreManager".

It was at this point that I had realised that I had added next to no comments for clarity in my code, so when writing this next script for the "ScoreManager" object, I made sure to comment above each function. Here is an example:

    // Visually updates the score for player clarity.
    void UpdateScore()
    {
        TextScore.text = "" + score;
    }

Finally, my work on component 4 has began. Since both the bumper and slingshot are functionally similar, I decided to only create a bumper object and place in appropriate locations. The actual model was made by combining a series of cylinders. It partially resembled a purple Lego stud, which looked really appealing so I decided to keep that appearance.

When scripting the bumper, The tutorial I had been following was creating issues due to incompatibility with the component-based design of this assignment. This meant that I had to figure out how to do this without a guide, as I had done for practically everything else past the initial stage creation. I did some scripting and tried to make use of the "ForceMode.Impulse" function to launch the ball, but also made use of ChatGPT once again to refine it since I was repeatedly having syntax errors. I also made the scoreValue from each bumper public, so it can be altered dynamically based on difficulty to reach a specific bumper.

After adding all my previous components to the final project and performing many tiny adjustments, my game was fully functional. The player can launch a pinball, hit it around with flippers, have it bounce off bumpers, have it respawn above the spring before launching with the space bar, and all the while gain points. After working on this game, I feel a lot more confident in my ability to work in unity and had to research things online far less than I thought I would have to initially. I have kept note of how to launch objects using the "Impulse" function, as well as referencing variables created in other scripts or finding tags across a single scene. I also feel significantly more confident working with rigidbodies and collision meshes.

In conclusion, while I struggled at times and required additional help, the game I have right now would (in my opinion) make a very good base for a more polished pinball game, which I may complete in my own time.
