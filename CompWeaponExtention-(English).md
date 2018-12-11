# CompWeaponExtention
Basic weapons were only able to rotate around body center.  
Also, it was hard to express long-length weapons like the two-handed swords.  

**CompWeaponExtention** solve these limitations and allow you to vary the weapon position when pawn are drafted or not.  

## Example
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/%EB%B9%84%EA%B5%901.png?raw=true)     
Image 1 is a two-handed sword with a **CompWeaponExtention**.  
Image 3 is the position of vanilla.

**CompWeaponExtention** has 2 Field.  
For each direction
* position
* angle

### Position
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/zxcvxcv.png?raw=true)  
**position** will shifted by X, Y, Z from body center.  
On the left, custom `position` are applied.    
  
Below is an example based on each direction.  
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/xxx.png?raw=true)  
```xml
	<southOffset>
		<position>(0.25,0,0.25)</position>
		<angle>-135</angle>
	</southOffset>
```
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/zzzzz.png?raw=true)  
```xml
	<northOffset>
		<position>(-0.25,0,0.35)</position>
		<angle>-135</angle>
	</northOffset>
```
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/yyy.png?raw=true)  
```xml
	<eastOffset>
		<position>(0.15,-0.03,0.25)</position>
		<angle>-135</angle>
	</eastOffset>
```
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/aaaa.png?raw=true)  
```xml
	<westOffset>
		<position>(-0.15,0,0.25)</position>
		<angle>-135</angle>
	</westOffset>
```
### Exception
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/zznz.png?raw=true)  
`CompWeaponExtention` are basically set so that when pawn look north, the weapon is behind the pawn.   
If you want to see the weapon in front of the pawn when the pawn is looking north, add 0.04 to the Y value.   
Conversely, if you want pawn's weapon to go back to pawn when pawn looking south, put -0.04 in the Y value.  

  
## Angle
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/angle.png?raw=true)  
You can rotate the angle based on the above `position`.
It will rotate based on the base image, positive values will rotate clockwise, negative values will rotate counterclockwise.

Note that **equippedAngleOffset** and **angle** are other variables.
**equippedAngleOffset** This variable is provided as a default,so it calculates the angle when draft and attack.  


## Complete code for example
```xml
	<ThingDef ParentName="BaseMeleeWeapon_Sharp_Quality">
		<defName>SYS_TwoHanded</defName>
		<label>TwoHanded Sword</label>
		<equippedAngleOffset>-120</equippedAngleOffset>
		. . .
		<comps>			
			<!-- Custom Weapon Position -->
			<li Class="SYS.CompProperties_WeaponExtention">
				<northOffset>
					<position>(-0.25,0,0.35)</position>
					<angle>-135</angle>
				</northOffset>
				<southOffset>
					<position>(0.25,0,0.25)</position>
					<angle>-135</angle>
				</southOffset>
				<eastOffset>
					<position>(0.15,-0.03,0.25)</position>
					<angle>-135</angle>
				</eastOffset>
				<westOffset>
					<position>(-0.15,0,0.25)</position>
					<angle>-135</angle>
				</westOffset>
			</li>
			<li Class="SYS.CompProperties_Sheath">		
				. . .
			</li>
		</comps>
	</ThingDef>
```