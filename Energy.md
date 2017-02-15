For the eco-system we want the possibility to easily control the population size.  
This, for grasslers, can be controlled by changing some variables:  
  
grass growth    // How much grass grows per time step. (On one node)  
grass height    // As of now, the grass height (gH) can assume values between 0<gH<terrainHeight(tH), where 0<tH<1  
grass digestion // Energy yield from one harvest (For example; eat 0.4 grass, gain 40 energy)  
grass harvest   // How much grass the grassler can harvest on one action.  
movement cost   // How much one move + action costs.  
speed           // Since animals don't move every world time step, the grass will grow more often than the animals will move, meaning a world can sustain more slow animals than speedy animals.  
  
= Proposed solution: =
New constant: Sustainability = 10000 // Means the system can sustain 10000 grasslers  
One movement cost is defined as 1.  
Grass harvest = 1. // This means the grassler eats everything on the node at once. This should probably be scaled.  
Assume speed = 1, which is max speed.  
avgHeight = sum(height)/numNodes;  
  
Grass digestion = to be calculated  
Grass growth = to be calculated  