# Measurements
1. **Dimensions**: characteristics of measurement, e.g., length, time, mass, temperature.
2. **Units**: means of expressing dimensions. Some examples includes feet and meters for length, seconds and hours for time, kilograms and pounds for mass, and Celsius and Fahrenheit for temperature.
	- There are **fundamental units** that are the basic building block units that can be combined to form other units. These include meters for length, kilograms for mass, and seconds for time.
	- Moles can be used for any state of matter. Solids are preferably measured in grams. Liquids are preferably measured by its volume ($1~\text{cubic centimeter}^3=1~\text{milliliter}$). Gases are preferably measured in moles.
	- **Derived units** are units that build upon the fundamental units. An example is the Joule (J) whose unit is $kg\frac{m^2}{s^2}$, a measure of energy or work.
		- Examples of derived units include area ($m^2$) and volume ($m^3$), velocity ($m/s$), acceleration ($m/s^2$), jerk ($m/s^3$), density ($kg/m^3$), specific volume ($m^3/kg$), specific gravity ($\text{density}_{\text{substance}}/\text{density}_{\text{H}_2\text{O}}$), force ($ma$), pressure ($kg/m^2$), work ($Fd$), torque (rotational work), joules ($kg\frac{m^2}{s^2}$), power (Watts, $J/s$ or $Fv$), rate of heat transfer ($Q/s$, flux)
3. **Fourier's Principle of Dimensional Homogeneity**: "An equation which expresses a physical phenomenon must be algebraically correct and dimensionally homogenous."
	- For addition and subtraction, terms to an equation should have the same dimension. You generally can't (directly) add or subtract seconds to meters, or kilograms to pounds.
	- For multiplication and division, units should be treated like variables. For example, $2\text{ mol}\times2\frac{g}{mol}=6\text{ g}$ because mol in the first term cancels with the divisor mol of the second term; divisors and multiplicators cancel each other out
	- **Transcendental functions** are functions that output unitless values. These include logarithmic functions (like $ln(x)$), exponential functions (like $e^x$), trigonometric functions (like $sin(x)$, etc.), and hyperbolic functions (like $cosh(x)$).
4. **Conversion Factors**: conversion factors express the *relationship* between units that is used to change the units of a measured quantity without changing the value. Conversion factors follow the format of "x units per y units", and is therefore written as fractions.
	- The most basic example is a conversion factor for meters to kilometers: $1000\text{ m}/1\text{ km}$. This fraction states that for one kilometer, there are 1000 meters. Conversion factors just tell you how much of one unit is in another unit. It can even be for the same unit: 10 mL of sulfuric acid in 100 mL of water.
	- Continuing from the concept above, consider the unit for molar mass ($g/mol$)—this unit states how many grams one mole of a particle weighs. Remember: the *mole* is a standard of measurement that denotes a certain amount of particles (6.022×10²³ particles).
	- To apply this principle, try to find the total mass of a sample of sulfur that contains 0.75 moles of sulfur atoms, given that the molar mass of sulfur is 32.06 g/mol.

>[!SUCCESS]- Solution
>To find the total mass, multiple the molar mass (which tells you how many grams are in each mole) by the number of moles given:
>
>$$
>\require{cancel}
>
>\text{Mass} 
>= 0.75~\text{mol}
>\left( 32.06~\frac{\text{g}}{\text{mol}} \right)
>$$
>
>As previously discussed, the units can be treated like algebraic variables, and cancelled because one is a multiplicator and the other is a divisor.
>
>$$
>= 0.75~\cancel{\text{mol}}
>\left( 32.06~\frac{\text{g}}{\cancel{\text{mol}}} \right)
>= 0.75 \\
>\left( 32.06~\text{g}\right)
>$$
>
>$$
>= \boxed{24.045~\text{g S}}
>$$

# Conservation of Energy
1. **Work Equation**: $W = Fd$
	- The fundamental equation for mechanical work, defining work ($W$) as the energy transferred when a force ($F$) moves an object over a distance ($d$) in the direction of the force.
2. **Conservation of Energy** ("Energy Balance") uses the equation $KE+PE=W+Q$ where:
	- $KE$, equal to $\frac{1}{2}mv^2$, represents kinetic energy, "energy of motion", is the energy change due to a change in velocity (i.e., motion).
	- $PE$, equal to mass × gravity × height ($mgh$), represents potential energy, "stored energy due to position or state", an energy change due to change in height.
	- $W$ represents work done on or by the system, represented by a change in distance ($d$).
	- $Q$ represents heat transferred to or from the system. Changes in temperature is a change in energy.
	- $KE$ and $PE$ are forms of energy. $W$ and $Q$ are mechanisms by which energy is transferred between a system and its surroundings.

# Sample Questions
1. Calculate the mass of a bird that is 50 m above the ground with an energy of 250 J. Assume gravity is 10 m/s².

>[!SUCCESS]- Solution
>Two methods can be used to tackle this problem, depending on base knowledge:
>- Understand that the given energy involved is based on **potential energy** ($PE$) because of the given variables (especially height).
>	1. Recall that $PE = mgh$.
>	2. Rearrange the formula via algebra to isolate mass: $m = \frac{PE}{gh}$
>	3. Plug in values: $m = 250\text{ J}/(10\text{ m/s²})(50\text{ m})$
>	4. Solve: $\boxed{m = 0.5\text{ kg}}$
>- Locate where a unit of mass can be found, then reduce the units until mass is isolated:
>	1. Recall that a Joule's unit is $kg\frac{m^2}{s^2}$.
>	2. Cancel out $\frac{m^2}{s^2}$ by dividing the given energy variable by gravity ($\frac{m}{s^2}$) and height ($m$).
>		- $250~\text{kg}\frac{\text{m²}}{\text{s²}} ÷ 10~\frac{\text{m}}{\text{s²}} = 25~\frac{\text{m}}{\text{s}}$
>		- $25~\frac{\text{m}}{\text{s}} ÷ 50~\text{m} = \boxed{0.5~\text{kg}}$

2. Determine the energy obtained by a 500-gram circular object as it is pulled upslope as illustrated in the following diagram. Assume gravity is 10 m/s².
![[chem-q-01_a.png|300]]

>[!SUCCESS]- Solution
>- Again, you may understand that the energy being solved for is **potential energy** ($PE$) because of the statement "energy obtained as it is pulled upslope", i.e., as it increases in height. Based on the diagram, the change in height of the 500 gram (0.5 kg) circle is 20 cm (0.2 m).
>	1. Recall that $PE = mgh$.
>	2. Plug in values: $PE = 0.5~kg\times10~\frac{m}{s²}\times0.2~m$
>	3. Solve: $\boxed{PE = 1J}$
>- Locate how the joule can be formed from the given units:
>	1. Recall that a Joule's unit is $kg\frac{m^2}{s^2}$.
>	2. Start with the mass: 0.5 kg
>		- Multiply the mass by gravity: $0.5~kg\times10 \frac{m}{s^2} = 5~kg\frac{m}{s^2}$
>		- Multiply the mass by height: $5~kg\frac{m}{s^2} \times 0.2~m = \boxed{1J}$

3. A machine gun fires one bullet per second with a velocity of 700 m/s. If the mass of each bullet is 50 grams, what is the power of the gun?

>[!SUCCESS]- Solution
>- This time, the problem asks for the **power (W)** of the gun. Recall that power is equal to the amount of energy transferred per second ($J/s$). In this case, the energy is being transferred from the gun to the bullet.
>- To find $J$, determine that the energy being solved for is **kinetic energy** ($KE$) based on the presence of velocity as a variable. The mass of the bullet is 50 grams (0.05 kg).
>	1. Recall that $KE = 1\over2mv^2$.
>	2. Plug in values: $KE = \frac{1}{2}(0.05~kg)(700 \frac{m}{s}^2)$
>	3. Solve: $KE = 0.025~kg×490,000\frac{m^2}{s^2} = \boxed{12,250 J}$
>- To compute for *power*, simply divide $J$ by the rate of fire ($s$). In this case, since only one bullet is fired per second, $W=J/s$ is $W=12,250\over1$. Thus $W=12,250$.

4. A car's engine generates 100,000 W of power as it exerts a force of 10,000 N. How long does the care take to travel 100 meters?

>[!SUCCESS]- Solution
>This problem requires the use of two concepts: work and power. Work (in joules) is the force applied to an object ($F$) and the distance ($d$) over which the distance is applied: $W=Fd$. Power ($P$) is the amount of work done per second (watts).
>- Start with the equation for work: $W=Fd$. To determine the amount of work necessary to travel 100 meters, simply plug in the amount of force delivered and the distance to be travelled: $W=10,000~N\times100~m = 1,000,000 J$
>- To determine the amount of time required to fulfill the work required to travel 100 meters, the formula for power can be re-arranged to isolate time ($s$ for seconds), then the values can be plugged in and calculated:
>
>$$
>\begin{array}{alignleft}
>P=\frac{W}{s} ~~~\rightarrow~~~ Ps=W ~~~\rightarrow~~~ s=\frac{W}{P} \\
>s = \frac{1,000,000~J}{100,000~W} = \boxed{10 s}
>\end{array}
>$$
>
>Additional info: velocity can also be calculated when power and work is present: $v=P/F$, which checks out to be $100,000~W/10,000~N = 10~m/s$, where the velocity-distance-time formula, $v = d/t$, rearranged to $t=d/v$ checks out to be $t=100~m/10~\frac{m}{s}=\boxed{10 s}$.
>
>Another way to solve this problem is by starting from the equation for power ($P$) and "unfurling" it to create a formula that includes both work and power:
>
>$$
>\begin{array}{alignleft}
>P=\frac{W}{s} ~~~\rightarrow~~~ P=\frac{Fd}{s} ~~~\rightarrow~~~ Ps=Fd ~~~\rightarrow~~~ s=\frac{Fd}{P} \\
>s=\frac{(10,000~N)(100~m)}{100,000~W} = \frac{1,000,000~J}{100,000~W} = \boxed{10 s}
>\end{array}
>$$

4. A soundwave with a frequency of 200 Hz has a wavelength of 2 meters. What is the speed of the soundwave?

>[!SUCCESS]- Solution
>A soundwave is a wave. Recall the parts of a wave:
>
>![[chem-q-01_b.png]]
>
>The main properties of a wave include:
>1. **Amplitude**: the maximum displacement from the rest position (the height of the crest from the resting line). In a sense, this is the *strength* of the wave.
>2. **Wavelength**: the distance (length) between two identical points on adjacent waves.
>3. **Frequency**: the number of waves passing a point per second.
>4. **Period**: the time it takes for one wave cycle
>
>The question gives us the frequency and wavelength of a soundwave. To calculate the wave speed $v$, multiple the wave length $\lambda$ (how far the wave travels per cycle) and the frequency $f$ (how many cycles occur in a second)—$v=f\lambda$. In this case, $v=200~Hz\times2~m = \boxed{400 m/s}$

5. A vehicle of mass 2000 kg has four identical tires. If the pressure exerted by each tire on the ground is 500,000 Pa, calculate the area of each tire in contact with the ground. Assume that $g=10~m/s^2$

>[!SUCCESS]- Solution
>**Pascals (Pa)** are a unit of pressure. Pressure ($P$) is defined as the force ($F$) exerted in relation to surface area ($A$), given by the formula $P=F/A$.
>- First, determine the force applied by the truck. Force due to gravity is given by the formula $F_g=mg$ where $g$ is the gravitational constant. In this case, the force exerted by the truck is $F_g=2000~kg\times10~m/s^2=20,000~N$.
>- Next, rearrange the pressure-force-area formula to isolate area, then plug in the given values.
>
>$$
>\begin{array}{alignleft}
>P=\frac{F}{A} ~~~\rightarrow~~~ PA=F ~~~\rightarrow~~~ A=\frac{F}{P} \\
>A = \frac{20,000~N}{500,000~Pa} = 0.04~m²\text{ total surface area}
>\end{array}
>$$
>
>Finally, to determine the area for each tire, divide the total surface area between four tires: $0.04~m^2 ÷ 4 = \boxed{0.01 m²}$.

# Side Topics
1. **Allotropes**: different physical forms for the same element. For example, graphite (pencil lead), charcoal, and diamond are all allotropes of carbon.
2. **Volume Contraction**: a result of several molecular-level interactions. The given example was the mixture of 50 mL of water and 50 mL of ethanol. The resulting mixture will have a total volume of approximately 96 mL, and not 100 mL.
	- This occurs because the density of the fluid increases due to the interactions of water and ethanol: (1) they are both polar, so water and alcohol molecules form new hydrogen bonds with each other, "hugging" each other closer, which makes the solution denser; (2) ethanol molecules are able to slip in between the spaces between water molecules, similar to sand fitting in between rocks in a container.
3. **Ideal Gas Law**: $PV=nRT$, which relates the pressure ($P$), volume ($V$), number of moles ($n$), and temperature ($T$) of an ideal gas, where $R$ is the ideal gas constant. It is used to calculate gas's properties when the other three are known.
4. Laws of Thermodynamics

# Test Taking Strategies
1. **Approximate**. Especially for math questions, finding an approximate value that more or less singles out one of the answers in the multiple choice exam is an easy way to cut down on solving time. However, it's still best to answer precisely when possible.
