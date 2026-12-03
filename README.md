<br>
<h1>How do I achieve seamless level streaming similar to Alan Wake II?</h1>
<br>
<i>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>Thesis Project by Billy Becker</i></b><br>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Yrgo 2026</p>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img width="613" height="460" alt="AssetStreaming-crop" src="https://github.com/user-attachments/assets/a265ee91-dbe8-4da1-b049-82fbd963d952" />
<br>
Download project build: <link>https://drive.google.com/file/d/1K9WolvBBbuJOM32_UENi9wTxAMOqakSe/view?usp=sharing</i>
  <br><br><br>

<h2>Introduktion</h2>
<br>

I'm Billy, and this is my thesis project as student at YRGO's "Game Creator - Programmer" program in Gothenburg.<br>
I have a background in game design, and have dabbled in many game engines, DAWs, 3D modeling programs, bug tracking software and other tools but my primary experience with completed projects lie in Unity.<br>
That game design background is also where I've encountered the topic I've chosen to tackle for this thesis; seamless level streaming. Even before that I was also interested in how developers achieved (and tried to achieve) this in games.<br>
Like many other optimization fields it's a thankless task: When it's not perfect it can be very noticeable by players, but when it's working flawlessly it should ideally not be something they think about at all.<br>

<br>
The goal I want to work towards and hope to achieve with this project is then seamlessly streaming in subscenes into a main scene.<br>
Whether I manage to achieve that goal or not I expect to learn a lot about optimization, mostly within the context of Unity but also methods that are more engine agnostic. 
This is a field that in particular benefit games with larger levels and worlds, the types of games which I subsequently hope to be able to confer smart, studied development insights for.<br>
I also hope this thesis will be of use to anyone hoping to take their first steps toward level and asset streaming optimization.
<br><br><br><br>


<h2>How do I achieve seamless streaming similar to Alan Wake II?</h2>
<br>

Through this project I want to research and understand how level and asset streaming affect frame times, and how that effect can be minimized or even completely avoided.<br>
I specifically chose Alan Wake II as reference game due to having it fresh in memory the times in that game where the player enter a room through a door, only to seconds later exit through the same door and ending up somewhere different than where they came from. My assumption was that this was a very smooth level streaming happening as the player entered the second room.<br>
The first week of research did reveal that while Alan Wake II definitely uses some fancy level streaming, the particular moments I was impressed by was more a case of seamlessly transport the player WITHIN a level. While this is a really interesting and effectful technique, it's not quite where my interest lies. I chose to retain Alan Wake II as the aspirational target because while the method used isn't what I will be focusing on, the results are still what I hope to achieve from the player perspective.
<br><br><br><br>


<h2>Research</h2>
<br>

I started the research by looking for resources specifically on how Remedy handles level streaming, but as mentioned above this was a bit of a wild goose chase. Nazareno Urbano's (Remedy Entertainment) talk ["The Dark Place of 'Alan Wake 2': Crafting an Evolving Nightmare Dimension](https://www.youtube.com/watch?v=vyafiQG6XEU) was the video that made me realize the seamless transitions I experienced in the game was not what I technically aim to research, level and asset streaming.
<br>
I then fell down a design rabbit hole of how developers use level design to better hide the streaming of levels, famously the blast doors of Metroid only opening after the room is loaded and the "squeeze-through-a-tight-gap" technique that was and is still used to intentionally slow down the player so the level or assets can load. This is interesting, and I might look into implementing something like this for my project if there's time, but again is not what my research is about.
<br>
<br>
At this point I decided to start searching for Unity-specific resources on streaming since general resources seemed nigh-on impossible to find, at least as far as programming goes. The absolute majority of results from this new search topic came in the form of Unity's Addressables/AssetBundles system. My initial testing will compare basic, asynchronous and addressable (additive) streaming of scenes. Addressables in particular seems promising both for scenes and asset streaming, but as described in [Asset Streaming in Valheim](https://www.youtube.com/watch?v=Fzu2Das_1FU), a talk by a third-party consulting developer for Iron Gate which implemented asset streaming to Valheim post-launch.
<br>
A lot of the sources I came across also tended to discuss other, more general rendering optimization which goes hand-in-hand with optimizing streaming. Batching draw calls, impostors, LODs, etc. I will be looking into batching draw calls for sure, as I'm curious how it interacts with the AssetBundle and Addressables system.
<br><br><br><br>

<h2>Knowledge Sharing</h2>
<br>

The chosen context for my tests is Unity. Both because it's an environment I'm familiar with and because that's where I've previously encountered this topic.<br>
The product of my thesis project is intended to be a scene which streams in other ones additively, with UI elements to control which streaming techniques is being used. Data should then be possible to collect and record, both for loading times and most importantly for frame time data which is how effectiveness of each streaming method will be measured.<br>
The player character will be possible to control manually, but also possible to set to automatic movement to some degree.<br>
It will also contain a section for asset streaming, which is a secondary objective but one that should integrate well with Unity's Addressables system which I'll be implementing for scenes.<br>
<br>
<img width="843" height="527" alt="sceneOverview0" src="https://github.com/user-attachments/assets/ecbf769f-385a-4b6c-a038-450339c048da" />
<br><br>
&nbsp;&nbsp;&nbsp;&nbsp; - The north scene is a balanced terrain scene.<br>
&nbsp;&nbsp;&nbsp;&nbsp; - The south scene contains approximately 28.000 rock prefabs of the same kind.<br>
&nbsp;&nbsp;&nbsp;&nbsp; - The inner scene is for testing GameObject streaming speficically.<br>
<br><br>

These are the four (additive) scene loading methods I've decided to implement and compare based on my research:
| Basic | Asynchronous | Addressables (Scenes) | Addressables (GameObjects) |
|----------|-----------------|--------------------------|-------------------------------|
| (SceneManagement.LoadScene() | SceneManagement.LoadSceneAsync() | Addressables.LoadSceneAsync() | Addressables.LoadAssetAsync() |
| The basic way to load scenes in Unity.<br> No frills, just load a scene alongside those already loaded. | Loads a scene while minimizing blockage of other CPU tasks Unity wants to perform. | Loads a scene asynchronously according to user-set groupings of required components. | Loads asset(s) (GameObject, etc.) asynchronously according to user-set groupings of required components. |
<br><br>

The southern scene was purposefully filled with a large amount of items to better test load time differences, though this ultimately proved to have other drawbacks (the main one being the frame time graph clogging up due to poor overall performance, making it harder to parse). For this reason I made another version of the scene where each tree was replaced by a specific rock asset. This made it still take longer to load than the northern scene, which keeping frame times more stable once it does load.<br>
<br>


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="435" height="243" alt="fieldofTrees0" src="https://github.com/user-attachments/assets/6dd011a1-6cc5-4801-9000-b0991bf62d8e" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="433" height="243" alt="fieldOfRocks0" src="https://github.com/user-attachments/assets/a7e2f12b-fc95-43b6-a5a0-38841ad3f9a0" />
<br><br>

When it comes to asset streaming, I wanted to compare two methods: Normal instantiation of prefabs versus Addressables asynchronous loading of the same prefabs.<br>
The implementation of this went hand-in-hand with streaming scenes as GameObjects, and as I'll go into more in a later section had a much greater impact for assets even if the implementation was the same.<br>
<br>
I set up an interior space where no extra terrain would need to be rendered, sectioned into 5 distinct zones containing prefabs. These zones were then made into prefabs, and grouped into Addressables groups according to contained assets. The idea was to see the reduction in load times both comparing those load methods, but also whether multiples of already loaded prefabs would allow for faster streaming within this interior scene.<br>
<br>

<img width="425" height="318" alt="sketch" src="https://github.com/user-attachments/assets/c23eb53b-cf61-4c21-be7a-68445d947699" />
&nbsp;&nbsp;&nbsp;&nbsp;
<img width="543" height="303" alt="BillyBeckerThesisProj - Main - Windows, Mac, Linux - Unity 6 6 (6000 6 4f1) _DX12_ 2026-11-26 21_08_01" src="https://github.com/user-attachments/assets/0d243149-3c27-4c26-b45f-5081281a47f7" />
<br><br>

I encountered quite a few difficulties while implementing Addressables specifically. Firstly, while it was easy enough to create basic Addressable Groups and load those at runtime, properly releasing them from memory was a somewhat obtuse process. This was due to how Unity treats AsyncOperationHandles, variables used to keep track of each asynchronous operation to see their status as well as reference back to them on unload.<br>
Secondly, grouping assets together in a way that makes sense is a puzzle in itself; Which asset prefabs do a specific scene need? Which materials, meshes and shaders to those in turn need? I'll go into this further in the reflections section, but Addressables require a lot of attention.<br>
The fourth and final method of streaming I implemented for scenes was based on converting them to prefabs and loading those in. Easy enough to implement after already doing the same for individual GameObjects, but harder to optimize than any of the prior three.<br>
<br>
During the course of the project I came across various tangential optimization techniques that work hand in hand to ease rendering memory use. One of these is "batching draw calls": meshes which share materials can (at runtime) be combined into needing fewer draw calls per frame. This is extremely easy to just toggle on for applicable GameObjects in Unity, as it's just two clicks per prefab. All that's needed is knowledge of the assets themselves so you know whether they're compatible or not. There's also GPU instancing, a shader option which will batch draw calls even further for objects that share both the same mesh AND material.<br> 
For the "Rocks" version of the southern scene in my project, this made a huge difference on frame times after loading the scene! So while not technically a level streaming technique, this will reduce CPU bottlenecks which in turn will help with other CPU tasks (including level streaming).<br>
<br><br>
<img width="1071" height="719" alt="PerformanceLog_20261123_1304 (Async (Rocks)) txt - Notepad 2026-11-26 21_10_10" src="https://github.com/user-attachments/assets/b6e0f6ad-8be5-46d8-884b-50498bfa76c1" />
<br><br>
An important aspect of the Unity project was logging data in order to compare and analyze it. I had two aspects I wanted to record: Load times and, more importantly, frame times. The frame times will help me determine severity of frame time spikes, the main focus of my thesis question.<br>
To record this data, I implemented a log which displays every load time and a graph which shows frame-for-frame how long each take to render. One a button press these can be exported both as a text file and a PNG which displays all time frame data of the session, also calculating and outputting various important data points for that session (average FPS, max MS/frame, etc.). In hindsight they would have been more accurate and easier to read if I excluded the initial startup frame times as they tended to be an unavoidable spike in themselves.<br>
<br><br><br><br>

<h2>Results</h2>
<br>

This is are the latest recorded data sets for each loading type, using the "Rocks" version of the southern scene to make the graphs more readable.<br>
<br>
Basic loading:
<img width="1400" height="600" alt="PerformanceLog_20261123_1303 (Basic (Rocks))_Annotated" src="https://github.com/user-attachments/assets/cf1583e8-e936-4e4b-b85c-51252185fa13" />
<br>
Asynchronous loading:
<img width="1400" height="600" alt="PerformanceLog_20261123_1304 (Async (Rocks))_Annotated" src="https://github.com/user-attachments/assets/716af06c-a97d-451a-a1bc-8cb6d3a29afd" />
<br>
Addressables loading using scenes:
<img width="1400" height="600" alt="PerformanceLog_20261123_1305 (Addressable Scenes (Rocks))_Annotated" src="https://github.com/user-attachments/assets/f093d711-7b86-4a0d-b2c5-d6b1f9fe2ac6" />
<br>
Addressables loading using prefabs as scenes:
<img width="1400" height="600" alt="PerformanceLog_20261123_1351 (Addressables (Prefab (Rocks)))_Annotated" src="https://github.com/user-attachments/assets/60399787-8672-4624-8864-767a43f1bebd" />
<br>

<br><br>
Scene loading breakdown:<br>
| |Basic|Async|Addressables<br>(Scenes)|Addressables<br>(Prefabs)|
|---|---|---|---|---|
|<b>Slowest load time</b>| 0.0199999921023846 sec* | 0.866329094045796 sec | N/A** | N/A** |
|<b>Fastest load time</b>| 0.0199999921023846 sec* | 0.0280337932053953 sec | N/A** | N/A** |
|<b>Average FPS</b>| 191,6 | 208,4 | 205,2 | 173,5 |
|<b>Average MS/Frame</b>| 5,22ms | 4,80ms | 4,87ms | 5,76ms |
|<b>Highest MS/Frame</b>| 868,74ms | 216,56ms | 182,02ms | 1544,54ms |
|<b>Lowest MS/Frame</b>| 1,51ms | 1,34ms | 1,23ms | 1,57ms |
<br>
* Due to when Unity's SceneManagement considers a scene loaded, all values derived for loading times with this method show the same result.<br>
** Figuring out how to accurately record the load-in times for Addressables proved too time-consuming, but should technically be possible. Rather than inaccurate results I opted to forego this category.<br>

<br><br><br><br>
<h2>Reflections</h2>
<br>

Let's get it out of the way: The data on load times is largely useless. The "default" way SceneManagement loads scenes means loading time will show the same time every time.<br>
For Addressables, it should be possible to record accurate (or close-to accurate) data of loading times, but as this would have required refactoring some of the streaming functions I did not spend the extra time to investigate this thoroughly. As the loading time comparisons were a secondary goal, the decision felt justifiable.<br>
<br>
<img width="882" height="149" alt="PerformanceLog_20261123_0940 (Basic (Trees)) txt - Notepad 2026-11-26 21_17_04" src="https://github.com/user-attachments/assets/8a1aab35-7076-4fea-836b-cc1271f50bbd" />
<br><br>

On to streaming assets (prefabs in this case): For this I compared basic instantiation to Addressables being loaded asynchronously. This was quite honestly the most impressed I've been with Addressables. WIth relatively little tweaking of the resulting Addressables Groups on generating them, they almost completely eliminated frame time spikes. If the gains for Addressable scenes could compare, it would only be through much more optimization of those groups.<br>
As I'll go into a bit below, it's disappointing that this did not translate as well for loading entire scenes as Addressable prefabs.
<br><br>

And finally the main event; which loading methods produce the least frame time spikes?<br>
The answer is fairly straight-forward, but it's not a one-size-fits-all answer. Put simply, it depends on the scope of your project.<br>
The two contenders are Asynchronous loading, and Addressable scenes. The crux is that to get anything out of Addressables you need to puzzle together which assets those scenes need and when, and create Addressables Groups which overlap as little as possible. This means that Addressables is a solution which is best integrated at the start of the project and requires attention throughout it to get the most out of it. It's time consuming.<br>
<br>
Unity's SceneManagement.LoadSceneAsync() by comparison is as simple as adding that "Async" to the call. It will very slightly increase load times, which massively reduce frame time spikes on each call. In addition, it seemed to make frame time increases lower and lower each time an individual scene is loaded that same session.<br>
<br>
Streaming in scenes as prefabs using Addressables looked promising on paper given that it was a big bump for streaming in assets, but on implementing this I experienced the absolutely longest loading times of ANY test, and it didn't even result in smaller frame time spikes; on the contrary they were massive compared to Addressable scenes.<br>
Admittedly, there's a lot of tweaking that can be done to the Addressables Groups, and I'm sure it can be improved to some degree.<br>
<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="640" height="480" alt="4waysplitHQgif_1" src="https://github.com/user-attachments/assets/95da816b-9852-4034-a6fe-a90f15f05be2" />
<br><br>
To conclude, this is how I will be streaming scenes in Unity from now on:<br>
Using Addressable scenes with Addressable GameObjects for long-term projects, and SceneManagement's Asynchronous loading for everything else.<br>
Using the basic loading method advertised by most Unity tutorials seems like it shouldn't even be an option for loading additively, so I can say for certain I will not be doing this again.<br>
<br>
If I were to spend more time with this research, I have two main things I would want to focus on: Accurate recording of load times per streaming method, and a more in-depth look at Addressables Groups and how to structure them effectively.

<br><br>

<br><br><br><br>
Sources and references:<br>
- Add links to addressables tutorial and batching draw calls tutorial.
- Talks
