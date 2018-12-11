# CompSheath
Sheath are a feature not available in RimWorld. This component will allow to draw your weapon house and weapon in the sheath.  

## 기본
기본적인 오프셋에 대한 정보는 커스텀 무기 포지션과 동일합니다.  
커스텀 무기집에는 다음과 같은 인자가 있습니다.  

* fullGraphicData
* sheathOnlyGraphicData
* drawPosition
* 4방향 오프셋


## fullGraphicData
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/ex1.png?raw=true)  
`fullGraphicData`은 무기집과 무기가 꽂혀있는 모습의 텍스쳐입니다.  
 카메라가 바라보는 각도를 고려하여 제작해야합니다.  
  
## sheathOnlyGraphicData
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/ex2.png?raw=true)  
`sheathOnlyGraphicData`은 무기집만 있을때 모습의 텍스쳐입니다.  
역시 카메라가 바라보는 각도를 고려하여 제작해야합니다.  
  
## drawPosition
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/SB.png?raw=true)  
`drawPosition`은 기본적으로 지원하는 offset의 Y값 처리를 담당합니다.  
side로 할 경우 모든 Y값에 0.039가 더해져 기본적으로 무기집의 택스쳐가 캐릭터 앞에 배치되게 됩니다.  
back으로 할 경우 남쪽을 쳐다볼때 자동적으로 텍스쳐가 등 뒤에 배치되게 됩니다.  

## 4방향 오프셋
이는 커스텀 무기 포지션에서 다루는 오프셋과 동일합니다.  
무기집은 `equippedAngleOffset`이나 `커스텀 무기 포지션.angle` 값에 영향을 주거나 받지 않습니다.  


## 예시용 양손대검 전체 코드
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