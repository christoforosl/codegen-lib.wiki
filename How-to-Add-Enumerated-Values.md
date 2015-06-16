
Sometimes fields that return Integer or Long values need to use enumerated values.  Take for example a statusId field in a table called project.  You could create a table called projectStatus with projectStatusId field referenced by project.statusid field.  To specify this as an enumerated property:
   1. Create an Enumeration in VB/C# with values from projectStatus table.  For Example:
```
public enum enumProjectStatus {
    STARTED=1, FINSHED, IN_PROGRESS
}
```

   2. In the Generator XML add the following tag just before the <tables> attribute:
```
<enumerationFields>
    <enumarationField tableName="project" 
                      fieldName="statusId" 
                      enumType="enumProjectStatus" />
    <!-- Add other enumarationField tags here -->
</enumerationFields>
```

   3. This will result in this property generated:
```
public virtual EnumProjectType? PrProjectTypeId {
        get {
		return (EnumProjectType?)_ProjectTypeId;
	}
	set {
		if (ModelObject.valueChanged(_ProjectTypeId, value)) {
			if (!this.IsObjectLoading) {
				this.isDirty = true;
				this.setFieldChanged(STR_FLD_PROJECTTYPEID);
			}
			this._ProjectTypeId = (System.Int64?)value;

		}
	}        
}
```
