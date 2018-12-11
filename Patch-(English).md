## Patch
If you want to add compatibility to your weapon mod, you can create a patch file in the folder below.  
![](https://github.com/jhjjgu0115/RimStorage/blob/master/SYS/zxczxcv.png?raw=true)  
  
It is important to note that **Comps** is present in each weapon definition.  
### If the weapon definition has comps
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
					<xpath>Defs/ThingDef[defName="SYS_TwoHandedA"]/comps</xpath>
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


### If the weapon definition doesn't have comps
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