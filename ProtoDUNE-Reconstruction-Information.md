# Timing
Inside LArSoft there are at least three distinct units of time:
1. Geant4 Time
2. Electronics Time
3. Ticks Time

Due to the trigger time included in the simulation, the Geant4 time does not start counting from the same time as the electronics or ticks time.  Pandora reads in 2D Calo Hits using the hit->GetPeakTime() function, which returns a time in ticks.  This means all times inside Pandora have the trigger offset time applied automatically.

On 18th September 2018, the conversions between the various timing schemes are as follows:
* Geant4(x)[ns] -> Electronic(y)[us] : y = 0.001x + 250
* Geant4(x)[ns] -> Ticks(y) : y = 0.002x + 500
* Electronic(x)[ns] -> Ticks(y) -> y = 2x

This is consistent with a 2MHz clock (i.e. 1 ns is 2 ticks)