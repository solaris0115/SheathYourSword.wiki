## 패치
만약 여러분의 무기 모드에 호환성을 추가하고 싶다면 아래 폴더 위치에 patch파일을 만들어 주시면 됩니다.  
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/zxczxcv.png?raw=true)  

주의해야할 점은 **abstract**정의에 **comps**가 있는것이 아닌 각 무기정의에 **comps**태그가 있는지 확인하셔야합니다.
### 무기 정의에 comps가 있는 경우
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Patch>
	<Operation Class="PatchOperationFindMod">
		<mods>
			<li>SheathYourSword</li>
		</mods>
		<match Class="PatchOperationSequence">
			<success>Always</success>
			<operations>
				<li Class="PatchOperationAdd">
					<xpath>Defs/ThingDef[defName="Your weapon defName"]/comps</xpath>
					<value>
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
					</value>
				</li>
			</operations>
		</match>
	</Operation>
</Patch>
```


### 무기 정의에 comps가 없는 경우
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Patch>
	<Operation Class="PatchOperationFindMod">
		<mods>
			<li>SheathYourSword</li>
		</mods>
		<match Class="PatchOperationSequence">
			<success>Always</success>
			<operations>
				<li Class="PatchOperationAdd">
					<xpath>Defs/ThingDef[defName="Your weapon defName"]</xpath>
					<value>
						<comps>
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
					</value>
				</li>
			</operations>
		</match>
	</Operation>
</Patch>
```