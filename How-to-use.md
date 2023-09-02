### Global no warning
Global warning suppressor is used to generate warning suppression for all assemblies.<br/>
![](https://github.com/BelicusBr/com.cobilas.unity.warningsuppressor/blob/main/Documentation~/Image/UseGlobalNoWar.png)<br/>
Enter CheckID in the field below 'No War' and end with ';'.<br/>
![](https://github.com/BelicusBr/com.cobilas.unity.warningsuppressor/blob/main/Documentation~/Image/UseGlobalNoWar2.png)<br/>
```
exp:
	IDE0017;IDE0018;IDE0019;
```
### Individual no warning
Local warning suppressor creates specific deletions for each assembly.<br/>
![](https://github.com/BelicusBr/com.cobilas.unity.warningsuppressor/blob/main/Documentation~/Image/IndividualNoWar.png)<br/>
#### Applay no warning
This option ensures that local suppression is applied at the expense of global suppression.
#### Applay global no warning
This option applies global suppression if local suppression is not checked.
#### No War
Enter CheckID in the field below 'No War' and end with ';'.
```
exp:
	IDE0017;IDE0018;IDE0019;
exp[For object members]:
	//~F:For field
	//~P:For property(Including indexers)
	//~T:For type(As class, delegate, enum, interface, and struct)
	//~M:To method(Including constructors, deconstructors, and operators)
	//~E:For event
	IDE0051>~M:NameSpaceTest.ClasseTest.MethodTest;IDE0051>~M:NameSpaceTest.ClasseTest.MethodTest(System.Int32);
```