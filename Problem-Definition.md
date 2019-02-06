|Sr No.| Questions such as| Answer of the question| Category|
|-------|--------------- |------------------|----------|
|1) |	What kind of bot do you want?| An excavating bot that digs the soil. |Objective
|2) |	Should it be portable or not?| Yes, it should be portable and user-friendly. |Objective
|3) | 	Where do you want to use this bot?| On Earth (mountainous and hilly regions) and on Lunar surface. |Objective
|4) |    What other features are expected?| It should work steadily even on the inclined planes and should be safe to use. |Objective
|5) |	How much should it cost?| Not more than INR 4000. |Constraint
|6) |	What is the maximum weight of the bot?| 3 kg. |Constraint
|7) |   What is the minimum amount of sample should the bot collect? | 5 cubic cm. | Constraint
|8) | How deep do you want the bot to dig the soil? | At least 5 cm. | Constraint 
|9) |  Should the bot sense moisture level in the soil?| Yes, it should. |Function
|10) |   Should the bot detect the obstacle?| Yes, it should. |Function
|11) |  Should the bot store the collected sample? | Yes, it should. | Function 
|12) | Should the bot be controlled wirelessly? | Yes, it should. | Function
|13) | Should the bot have the ability to be controlled by wired control remote as a backup? | Yes, it should have wired control compatibility. | Function

# Requirement  table  from  the  survey
| Requirements | Observation and from  Lit.survey |
|-----------------|------------------|
| 1) Locomotion | Track-and-wheels is necessary for the bot to be moved. |
| 2) Moisture sensing | For the proper mobility and excavation the bot should sense the moisture in the soil. |
| 3) Control | For the proper functioning of the bot. |
| 4) Wireless Communication | This is essential to so that the bot can be controlled easily. |
| 5) Obstacle Detection and Sensing | Obstacle detection acts as the major role for the bot to be safe. |

# 1.1 List of design objectives
| SR No  | Objectives |
| ------------- | ------------- |
| a | The bot must be safe to use. |
| b | The bot should be user-friendly. |
| c | The bot should be able to dig the soil. |
| d | The bot should be able to store the collected sample. | 

   
# 1.2 Prioritize the identified design objectives
## Pair-wise Comparison Chart(PCC)
 |Objectives| Digging Ability | Collection | User friendly | Safe to use |Score|
|-----------|-------|---------|------------|-----|-------|
| Digging Ability |*******|   1    |   1     |   1    |  3   |
| Collection |   0   |*******|   1    |   1   |  2   |       
| User friendly |  0   |   0   |*******|  1   |  1   |
| Safe to use |   0   |   0   |   0   |*******|  0   |

# Ranking  of  objectives  in  decreasing  order  of  their  importance 
1) Digging Ability 

2)  Collection

3) User-friendly

4) Safe to use

# Problem  definition  version  1.1: 

##  ISRO in its next Chandrayan project is willing to have an autonomous excavation bot which can be useful in collecting sample (mud, sand or gravel) for scientific study. The bot should be able to dig the soil. The bot must be easily controlled by the user and also should not harm the users.

# 1.3    List  of  constraints:

1) Price of the bot should not exceed 4000 rupees.

2) The bot must be able to dig at least 5 cubic cm of soil.

3) The bot should not weight more than 3 kg.

4) The bot should at least dig 5 cm deep in the soil.


# Problem  definition  version  1.2:

##     ISRO in its next Chandrayan project is willing to have an autonomous excavation bot which can be useful in collecting sample (mud, sand or gravel) for scientific study. The bot must be easily controlled by the user and also should not harm the users. The price of the bot must not exceed INR 4000, it should at least dig 5 cubic cm of soil, should not weigh more than 3 kg and it should be able to dig 5 cm deep in the soil.



# 1.4	 List  of  functions:

1) It should store the sample collected. 
  
2) It should sense the moisture in the soil.

3) It should be able to analyse the obstacles in its way.

4) It should be wirelessly controlled.

5) In the case of control emergency, it should also be controlled by a wired control system(wired control remote).

#    Problem  definition  version  1.3:

##      ISRO in its next Chandrayan project is willing to have an autonomous excavation bot which can be useful in collecting sample (mud, sand or gravel) for scientific study. The bot must be easily controlled by the user and also should not harm the users. The price of the bot must not exceed INR 4000, it should at least dig 5 cubic cm of soil, should not weigh more than 3 kg. The bot must store the excavated samples. It should sense the moisture content in the soil. It should be able to analyse the obstacles in its way. It should be controlled wirelessly. In the case, if the wireless control system fails, a wired control system(wired control remote) should be able to control the bot.  





                       
