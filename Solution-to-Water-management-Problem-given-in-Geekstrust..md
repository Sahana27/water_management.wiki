## Problem 1 Solution

### INPUT:
ALLOT_WATER 2 3:7
ADD_GUESTS 2
ADD_GUESTS 3
BILL

Assumption :
Total number of days: 30
Total number of ltr allowed per person: 10 ltrs
2BHK = 3 people
3BHK = 5 people
Corporation Water - Flat rate of Rs. 1 per litre
Borewell Water - Flat rate of Rs. 1.5 per litre

Tanker Bill Slab
 • 0 to 500L - Rs. 2 per litre
 • 501L to 1500L - Rs. 3 per litre
 • 1501 to 3000L - Rs. 5 per litre
 • 3001L+ - Rs. 8 per litre

Total people = 8
Total guests = 5
Total Borewell + Coorpotion parts = 3+7


## Total Water Consumption : 
Total water consumption = Total people * number of ltrs per person * number of days
Total water consumption = 8 * 10*30 = 2400 ltrs
 
Total tanker water consumption = Total number of guests * Number of ltrs per person * number of days
Total tanker water consumption =  5 * 10 * 30 = 1500 ltrs

Total water (borwell + corporation) =  Total Water consumption  - Total Tank water Consumption
Total water(borewell + coorporation) = 2400 - 1500 = 900 ltrs

## Corporation Amount calculation
Total water allowed to flat * Rate of Corporation * Ratio/Total part of Corporation + Borwell
900 * 1 * 3/(3 +7) = 270

## Borewell Amount calculation
Total water allowed to flat * Rate of borewell * Ratio/Total part of Corporation + Borewell
900 * 1.5 * 7/(3 +7) = 945

## Tanker Amount Calculation based on the slab
Iteration 1 :
Remaining water = 0
slab diff = 500 - 0 = 500
slab rate = 2 
Remaining water = Total consumption of tanker water - slabdiff  = 1500 -500 = 1000
bill += slab_diff* slab_rate 
bill += 500 *2 = 1000

Iteration 2 :
Remaining water = 1000
slab_diff = 1500 
slab_rate = 3
Remaining water = Total consumption of tanker water  - slab diff = 1000 -1500 = 0
bill += 1000 * 3 = 3000  + 1000 = 4000

Total Bill = Coorporation Bill + Borewell Bill + Tanker Bill
Total Bill = 270 + 945 + 4000 = 5215




