# CompSheath
Sheath are a feature not available in RimWorld. This component will allow to draw your weapon house and weapon in the sheath.  

## Basic
The information about the basic offset is the same as the [CompWeaponExtention](https://github.com/jhjjgu0115/SheathYourSword/wiki/CompWeaponExtention-(English)).  
**CompSheath** has the following arguments:  

* fullGraphicData
* sheathOnlyGraphicData
* drawPosition
* 4-direction offset


## FullGraphicData
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/ex1.png?raw=true)  
**fullGraphicData** is a texture with a weapon house and a weapon.  
Make sure that the angle of the camera is taken into consideration.
  
## SheathOnlyGraphicData
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/ex2.png?raw=true)  
**sheathOnlyGraphicData** is a texture that looks like a weapon house only.
You should also consider the camera's angle of view.
  
## DrawPosition
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/SB.png?raw=true)  
**drawPosition** handling the Y value of the offset that is supported by default.  
**side**, all the Y values are added to the value 0.039, so the weapon's texture is placed in front of the character in all directions.  
**Back**, the texture will automatically be placed behind pawn back when pawn look at the south.  

## 4-direction offset
This is the same offset that is covered in the **CompWeaponExtention**.
The sheath does not affect or receive the value of `equippedAngleOffset` or `CompWeaponExtention's angle`.


## Complete code for example
```xml	
	<ThingDef ParentName="BaseMeleeWeapon_Sharp_Quality">
		<defName>SYS_TwoHanded</defName>
		<label>TwoHanded Sword</label>
			. . .
		<comps>
			<li Class="SYS.CompProperties_WeaponExtention">
				. . .
			</li>
			<li Class="SYS.CompProperties_Sheath">		
				<sheathOnlyGraphicData>
					<texPath>Things/TwoHanded_Sheath</texPath>
					<graphicClass>Graphic_Multi</graphicClass>
				</sheathOnlyGraphicData>
				<fullGraphicData>
					<texPath>Things/TwoHanded_Full</texPath>
					<graphicClass>Graphic_Multi</graphicClass>
				</fullGraphicData>
				<drawPosition>Back</drawPosition>
				<northOffset>
					<position>(0,0.05,0)</position>
					<angle>20</angle>
				</northOffset>
				<southOffset>
					<position>(0,0,0.1)</position>
					<angle>20</angle>
				</southOffset>
				<eastOffset>
					<position>(-0.25,0,0.1)</position>
					<angle>50</angle>
				</eastOffset>
				<westOffset>
					<position>(0.25,-0.03,0.1)</position>
					<angle>-50</angle>
				</westOffset>
			</li>
		</comps>
	</ThingDef>
```