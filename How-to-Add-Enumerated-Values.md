
Sometimes fields that return Integer or Long need to use enumerated values.  Take for example a projectTypeId field in a table called project.  You could create a table called projectTypes with projectTypeId field referenced by project.projectTypeId field.  To specify this as an enumerated property:

   1. Create an Enumeration in VB/C# with values from projectTypes table.  For Example: <br/>
    ```c#
    public enum EnumProjectType {
        INTERNAL=1, EXTERNAL, OUTSOURCED
    }
    ```
    
   2. In the Generator XML add the following tag just before the <tables> attribute:
    ```xml
    <enumerationFields>
        <enumarationField tableName="project" 
                      fieldName="projectTypeId" 
                      enumType="EnumProjectType" />
    <!-- Add other enumarationField tags here -->
    </enumerationFields>
    ```
    
   3. This will result in this property generated:
    
   Note that this._ProjectTypeId field is defined as per original database datatype, ie System.Int64?
       
    ```c#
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
