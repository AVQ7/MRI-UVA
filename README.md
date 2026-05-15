# MRI-UVA


# T1-mapping
This repo:
- Estimates T1 values from Change Across Repition Time (TR)
- Fits saturation recovery T1
- Uses least_squares / curve_fit 
- Equation is B*(1 - exp(-TR/T1))
- Fits B and T1
- T1 values are in ms
- Stores both B map and T1 map
  
JHU repo (https://github.com/imr-framework/vs-tabletop/blob/main/vstabletop/workers/game6_worker.py):
- Uses TI (inversion time) values
- Fits inversion recovery T1
- Uses curve_fit
- T1 equation:  a * (1 - 2 * np.exp(- X / b))
- Converts TI ms -> seconds, then T1 seconds -> ms
- Stores only the T1 map
