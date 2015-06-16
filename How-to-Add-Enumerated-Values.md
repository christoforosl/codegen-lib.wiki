# How to Add Enumerated Values

Sometimes fields that return Integer or Long values need to use enumerated values.  Take for example a statusid field in a table called project.  You could create a table called projectStatus with projectStatusId field referenced by project.statusid field.  To specify this as an enumerated property:
   1. Create an Enumeration in VB/C# with values from projectStatus table.  For Example:
```
public enum projectStatus {
    STARTED=1, FINSHED, IN_PROGRESS
}
```

   2. In the Generator XML add the following tag just before the <tables> attribute:
```
<enumerationFields>
    <enumarationField tableName="Project" fieldName="ProjectTypeId" enumType="EnumProjectType" />
</enumerationFields>
```
