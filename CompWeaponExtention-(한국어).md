# CompWeaponExtention
기존의 무기는 신체 중심으로 각도 회전만 가능했습니다.  
또한 양손대검과 같이 긴 길이의 무기에 대해 표현하기 힘들었습니다.  
커스텀 무기 포지션은 이러한 제한을 풀어주고 비조준시 무기를 들고 있을때 무기 위치를 다양하게 표현할 수 있도록 해줍니다.  


## 예제
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/%EB%B9%84%EA%B5%901.png?raw=true)   
1번 이미지가 커스텀 무기 포지션이 적용된 양손대검입니다.  
3번 이미지는 바닐라의 기본적인 무기 텍스쳐의 포지션입니다.  

커스텀 무기 포지션은 2개의 필드로 구성되어있습니다.  
* XYZ의 좌표
* 무기 각도


### 좌표
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/zxcvxcv.png?raw=true)  
좌표는 기존의 드로잉 포지션으로 부터 X,Y,Z 값만큼 이동시킨 위치에 이미지를 배치해줍니다.   
왼쪽은 커스텀 좌표가 적용된 모습이고 오른쪽은 기본 좌표만 적용된 모습입니다.  
  
  
아래는 각각 좌표에 따른 예시입니다.  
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
### 예외
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/zznz.png?raw=true)  
커스텀 무기 포지션은 기본적으로 북쪽을 바라볼때 무기가 캐릭터의 뒤편으로 가도록 설정되어있습니다.  
만약 캐릭터가 북쪽을 바라볼때 캐릭터 앞에 무기가 출력되기 원한다면 Y값에 0.04를 더해주시면 됩니다.  
반대로 남쪽을 바라볼때 무기가 뒤로 가기 원한다면 Y값에 -0.04을 넣어주시면 됩니다.  
   
  
  
## 각도
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/angle.png?raw=true)  
위의 좌표를 기준으로 각도를 회전시킬 수 있습니다.  
기본 이미지를 기준으로 회전을 하게되며 양수값은 시계방향으로 음수값은 시계 반대방향으로 회전하게 됩니다.  

주의해야할 점은 `equippedAngleOffset`과 `xxOffset.angle`은 다른 다른 변수입니다.  
`equippedAngleOffset`은 바닐라에서 기본적으로 제공되는 변수로 기본 소집시,그리고 공격할때 무기의 각도롤 변경해줍니다.  


## 예시용 양손대검의 전체 코드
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