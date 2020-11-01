# Log Date: 10/6/2020
Kind of started a bit late due to classes, but I have an idea in mind. Remember the Gun game mode in the Call of Duty games? Those were fun when you're not on the receiving end. That could be  a really simple an easy premise to do this project on. I'll take it! Now all I need is a level.
# Log Date: 10/7/2020
Still kind of late to do this at almost 10:00 pm at night. Along with other classes, I may not have time to think this one out thoroughly and have to go with the first one that pops into my head. From the Overwatch map it's polygonal, but irregular so the spawn locations won't be camped that much. I'll stick with the polygonal format and keep it a bit symmetrical for easier work purposes. I already know after saying that it needs to change real soon.
![Level Layout](https://user-images.githubusercontent.com/55363044/97816776-25675f80-1c5d-11eb-91f2-f25ecb529e0e.png)
# Log Date: 10/13/2020
Forgot how long the mapping process takes, especially with the texture problem I haven't figure out yet.
# Log Date: 10/14/2020
I finally finished the Greyboxing! It took even more time than I thought because I needed it to house more elements to make it less predictable. My only gripe about the whole thing is I had to resize parts of the map a lot. Making it big in general may seem like a good idea to see every detail, but it leaves giant empty voids of nothingness for the player. I was able to fix it by coupling the map up with platforms, walls, and columns to break up barren areas.
# Log Date: 10/15/2020
These are the Youtube preview and video links for the Quake greyboxing map. I went for an open map derived from my top down image and of the training ground in Call of Duty: Black Ops 3. It's a start, but I'm interested in how I can include balanced verticality to the map so there can be play in different planes of the map.
![Youtube preview](https://user-images.githubusercontent.com/55363044/97125694-b5a82080-1702-11eb-9477-b84c908c124d.jpg)

Youtube video(https://youtu.be/gmVUw1SZBjI)

# Log Date: 10/17/2020
I'm reviewing the feedback from playtests that were understandably reasonable. Most of them favored a mechanic from a weapon to be implemented in the level. I mostly centered the form to talk about the main aspects of the map such as the sheer size of it and platforms it had. One of the intriguing pieces of data I've gotten were different ideas to improve the game to develop a certain theme. It was exactly what I was hoping for since I couldn't wrap my head on how I could make the map engaging if it's huge. From what I gather, I didn't have much a specific theme in general in my map. One of the responses though it was a rush job because a lot of its elements didn't make sense. Nothing was necessarily connected. In addition, while I was playing with them, I found out the range for the weapons are nearly unlimited! The players could snipe other players with a shotgun! That seemed obviously unfair, especially when they get constantly ambushed by them. Based on that, I definitely need to make the overall map smaller. That way, the long views of player will be reduced.
![image](https://user-images.githubusercontent.com/55363044/96831282-614f2900-1402-11eb-8e03-5559e2204e09.png)

# Log Date: 10/19/2020
One of the most requested weapons to add on my map were the rocket launchers so players can rocket jump to bigger heights, so I added them and fixed up the high points with trains to make them accessible along with a teleporter.
![Before](https://user-images.githubusercontent.com/55363044/96858309-b3ee0c80-1425-11eb-8df0-5388d9a98135.png)

![After](https://user-images.githubusercontent.com/55363044/96858039-5f4a9180-1425-11eb-9cdb-ae433baaf385.png)

# Log Date: 10/20/2020

I didn't have much of a direction going with what I was doing before. Looking back on it, I really understood why the playtests showed players couldn't make sense of the map. It didn't have an intention or a gimmick that connected the elements together. At first it was giant blocks the covered a giant cube. Now it's various pathways and travel points players can go to for autonomy and small enough to encounter an opponent faster. One of my biggest problems with this map was with every change I had to make the map smaller and smaller to eliminate the extra space. However, doing so, I was able to create a focal point at the middle of the map, and it became large enough compared to the others as a focal point. I decided to leave out the extra yellow walls because I saw them as unnecessary outside of providing the map's border. I also included the 4 giant pillars which are connected by a bar to give off a point of interest. With my previous design, almost any tall object would have been point of interest, but creating the tallest structure in the map with valuable items included increased its grandeur presence above the rest.
![Before](https://user-images.githubusercontent.com/55363044/96858755-51e1d700-1426-11eb-8233-1cf9e687f303.png)
![After](https://user-images.githubusercontent.com/55363044/96859600-4ba02a80-1427-11eb-9ed1-99580db0dc01.png)

# Log Date: 10/23/2020

I tried to get playtests in but the map kept crashing. I found out some entities had empty properties and the moving platforms were not working. The platforms were the problem because they didn't have a target to start moving to.

# Log Date: 10/24/2020

I'm currently looking over the playtests. Both surveys from before and after a few days mentioned focal points and said the map felt big. I'm thinking about adding lava to fix this. That way it provides a restriction for where the player can go while still retaining its size. I'm going to remember that for later.

# Log Date: 10/25/2020

I started adding Texture and lighting. Doing so, I was able to find a sneaky path corner that crashes my game by making a new one, selecting it, booting up the console window to find the hidden one's coordinates, and changing the selected one to those coordinates. Then I focused it on the new coordinates and found both! pretty smart of an idea I came up with. Good thing too because they were way off of the map. Beyond my scope.

# Log Date: 10/27/2020

The amount of texture and lighting may be more than I expected because of the size of the map. That's been the overlaying topic for the past few playtests, that it's too big. Actually now that I think of it, it might not be too big, but it feels big to the players because the height is immense to them and can barely find each other. Maybe I could explore my tunneling idea I had where there were 4 tunnels that each player goes through to get to the main play area.

# Log Date: 10/28/2020
Lighting is hard apparently. Every time I added a light, I had to add another one because the new light casted a shadow, and the new light I added couldn't fill up the shadow! Textures are done though. I put it to where players can tell each major area apart. I also manipulated some of the lighting to emphasize dangerous areas such as the lava having a sharply dark and ominous glow to it by having no lights around it but have lights on it so the players can obviously see it.

![ominous](https://user-images.githubusercontent.com/55363044/97791669-e70d6a00-1ba2-11eb-8f88-435d051c0d75.png)

# Log Date: 10/29/2020
I removed some lighting that was blocked by the brushes and overall finished the lighting finally. The playtests started to get common ideas with the play area being smaller along with difficult to reach items, which I was able to fix by adding lava at the bottom. One of the comments were about an area that they couldn't get out of, so I got rid of it entirely. Another mentioned the ability to clip through walls, which I found out was a placement issue and fixed how they linked up with the platform. The platforms in general were really nice according to the playtests and has room for improvement in the future.

![Feedback](https://user-images.githubusercontent.com/55363044/97818663-40d86780-1c69-11eb-9b36-b4a29afdd3b0.png)

All of the feedback was really constructive and useful to have. Even if I couldn't incorporate all of them in, I was still able to grasp the issues that stuck out to me the most. As a result, I'll keep them in mind for any other maps I make that fall into this predicament again.

# Log Date: 10/30/2020
I have finally completed my video walkthrough for the map! This and the map lighting were the most difficult since the size required a lot of it. If I wanted to change any more of the map, I'd explore more on the lighting and restructuring the map to not encompass a giant block, but some irregular shape the that fixes up the size issue. I could have multiple sections of the map spread out from each other and connected by teleporters.

![Preview](https://user-images.githubusercontent.com/55363044/97816630-13d18800-1c5c-11eb-8059-44374943ff32.png)

https://youtu.be/eoJuWwsxaw4