
***
## Introduction
> [City 17] is a traditional versus map of confogl match mode, which was added to zm very early, but previously there was only mapinfo (that is, only ban-tank-range), but so far there is no optimization such as blocking stuck spots, adding Si ladder, adding spawn spots, limiting pills position, and changing bullets;

  In addition, the map was so difficult, such as [map 3 bridge] [map 4 lonnnng distance] and [hard rescue];
  Based on the above I spent some time to do the 3 version of optimization, you can read about the major changes in this wiki. If you have suggestions for this , welcome reply in [discord](https://discord.gg/nNVbCyF2) , here are some tips:
1. The screenshot will use the preview in the l4d2 map tool (better recognition) , i can ensure that it is consistent with the reality
2. All content was verified (local + server), tested (8fd, 4v4, match)
3. Please engage in friendly discussions and provide reasons and drawbacks for inappropriate content. If there is a better plan, thank you very much
4. This page mainly shows the important changes, small changes (such as stuck spots) can be viewed in cfgs
5. The cfg modification package has been uploaded to the Git test library (not the zm library).
6. GH address https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/commit/2ef88191222ab99a123ff1f8e45c5a17e5323708
7. It will be submitted in 1 weeks, during which we hope you can download the change package to help test the feedback

**Links**
* Gitee (中/En) : https://gitee.com/AidenVii/versus_map_guide/wikis
* Github (En) : https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/wiki
* Bilibili (中文) : https://www.bilibili.com/read/readlist/rl812893

## Main
### [map 1] l4d2_city17_01
> remove too random pills

> tank-ban-range : none

* limit the pills position around alarm car

![m1-01](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/02a8f7f3-463e-4faa-86c5-05149c9d12c4)

* remove the white car near alarmcar

![1001](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/88bb49e6-0f04-4cef-abb9-2b3ee538fe8c)

* add van car/fence/barricade at saferoom

![1002](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/934b3df2-6fb4-45cf-b4da-7d37a4292c80)

* add box/rocks after saferoom help Si

![1003](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/336d52dd-f91e-4591-b082-ed41c75b61cb)

* add barrel around 1st door help Svv

![1004](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/f305eef5-89c8-4020-b407-8057c5d8710f)

* add 3 barrier around alarmcar help Svv do tank fight

![1005](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/950bfca1-a141-496b-8aa2-00fb30501b65)

### [map 2] l4d2_city17_02
> remove too random pills

> tank-ban-range : [unfair]0%-80%

> block the spit damage in elevator

* limit the pills position at event button/up the ladderr/elevator

![2001a](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/71e7aefe-e507-43c2-84eb-c19d32a11dc6)
![2001b](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/36b1523a-60e0-4441-941b-dd114eac2ef0)
![2001c](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/80b19c32-14de-40ed-a1a4-40c59f80f2f8)
* cancel the alarm sign collsion

![2002](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/c9ec9fc4-9bac-4a64-b174-8cc558ed050a)
* add handrails around event button

![2003](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/b974c1f3-bcdc-4b5d-b5d9-68eedbc6d7e2)

* add handrails/pipeset around long ladder

![2004](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/28503c40-28dc-4daf-8994-ac189c0eb34e)
![2004a](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/15bc7e6c-53bd-4c54-ac49-366d9961374f)
* add a table help svv around elevt (and improve light)

![2005](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/9ae37d4b-db31-40f0-b8d2-543fd94acad8)
* add a box left elevt exit

![2006](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/01e2dbbf-680e-46fb-8505-74c0252d7b5c)
* glow the new-human-ladder , when they press event button

![2007](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/6314df35-c5bd-4475-9015-4aa67476139d)

### [map 3] l4d2_city17_03
> remove too random pills

> tank-ban-range : [building]55%-68%

> remove the storm effect and logic relays

* limit the pills position at ruin building/broken stair/after event
![3000](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/9a37558f-fd30-4066-9b29-86eefb7abe83)
![3000b](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/0b739434-320a-46f3-9945-62d8048c8613)
![3000c](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/084dc573-67cb-4986-97a3-dea95c91e3e2)
* add a smg down the broken stair

![3001](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/4e49c297-81f2-43d8-9103-70e1305a1005)
* add lots of models around alarm car

![3002](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/7ec090c0-9aec-4d2a-b988-190e05964b86)
* add a Si ladder and box after ruin building

![3002a](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/9b168782-97a1-4c4f-a87f-7f76b6693c31)
* add a Si ladder and 2 barrels down the ladder

![3003](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/20ea58af-0487-4b08-8424-8ba3aa945f86)
![3003a](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/d1be5c7b-94f8-4bf7-a0a9-a4d49aa1d1f5)
* add some post/barrels model before event

![3004b](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/7f5fe14b-929a-4761-be65-80c579151cc2)
* add some models before end safedoor

![3005](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/08ade5d8-6d2c-41a9-a8d5-29d29e1347fc)

### [map 4] l4d2_city17_04
> remove too random pills

> tank-ban-range : [building]25%-68%

> set the pills number to 3

* limit the pills position at bridge event/crash house/minigun

![4000a](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/1aa42036-8561-4dba-8d48-9fad8a668722)
![4000b](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/391f1d17-13e1-41a8-b155-59ef15cf5ede)
![4000c](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/7738dee3-95ca-49d7-b494-6d5f49848718)
![4000d](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/1209e575-a836-4e38-9d08-110265e8dd44)

* add some post models around street
![4001](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/7ae50e8d-913b-4e6e-90b9-10d5a927ed18)
* add 2 handrails before big bidge

![4002](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/a5b38f06-30b0-49f8-a73e-a578c4e10ac6)
* add 2 human ladders down the bridge event (enable entil Svv press event button)
* there are about **23s** Svv need, from ground to big bridge

![4003a](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/f5fc8ca2-55df-4062-b08f-4615c8a9a40d)
![4003b](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/11583ae7-8dcb-4df4-9fbf-7559e95fbf4d)
* add 2 pipes after big bridge (Svv couldd use these get ground)

![4004](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/23c4a270-4a97-4d70-a13f-c7d2b6f97aea)
* add barricades, playwoods in the plane crash house

![4005](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/c24984fd-439c-4705-b574-8d65ace5f93b)
* add a Si ladder in the plane crash house

![4006](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/1a650342-34cb-45f2-8d92-245f4f2ad2c3)

### [map 5] l4d2_city17_05
> remove too random pills

> set the pills number to 3

> reset the finale script
* orgin stages : [2panic + 12s + 1tank + 12s + 2panic + 15s + 1tank + 10s]
* rework stages : [2panic + 12s + 1tank + 15s + 1panic + 10s]

> reset the distance score to 700

* limit the pills position ,2 on the platform/ 1 on rescue track

![5000](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/f7997d3a-06ac-47ef-93ac-ec518ba24229)
* add a hittable car on square

![5001](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/b90eebcc-ddcd-4adb-beed-b040aba86c98)
* add door with the container

![5002](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/6ec62d12-5635-4e4a-9bd9-ae6a68cd8d18)
* fix the final barrel collsion

![5003](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/4da70a2a-91ed-4b4f-89c7-00db5c48ab9c)
* add a Si ladder near stair into train room

![5004](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/faa050ce-bcb2-4b37-b797-a920cf4c0446)
* fix an ai tank stuck spot

![5005](https://github.com/AidenVii/Aiden_ZM_Custom_Maps_Moddify/assets/48006618/30171efa-fb97-4f0c-a6c3-17651d1d8b09)


