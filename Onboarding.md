# Onboarding Copilot with Customs / Cargowise

There are multiple ways to engage with Copilot to be able to get more productive working within the Customs / Cargowise codebase.

## Visual Studio / Rider

There is a built-in interface with Copilot from within IDEs like Visual Studio and Rider. When interacting with Copilot, it would typically have access to the solution that you currently have open. Depending on the task at hand, this _could_ be sufficient; for instance, refactoring some code that is specific to a country implementation or debugging a country-specific issue.

![Screenshot of Visual Studio's Copilot Chat interface](image.png)

Note that using Copilot in Agent mode is almost always preferable bearing in mind that any changes that are made to your code can be easily undone.

Examples of prompts that that have been useful when used within the Visual Studio / Rider context:

* Refactors that are confined to the solution for e.g. `Please refactor the highlighted code into a static method so that it can be reused` would create a new public static class with a single public static method with appropriate parameters, etc, replace the appropriate code with an invocation to the new method and compile the solution to ensure that everything builds.
* Explaining some code for e.g. `Tell me what the highlighted code is meant to be doing`
* Assessing the suitability of using a particular type or methodology e.g. `Can you please assess if ImmutableHashSet is the best type to use for the static readonly collections declared here`, `What would be the difference if I were to change them all to a HashSet` 

## Visual Studio Code

The biggest difference with Visual Studio Code is we're able to use Copilot from the context of the whole Cargowise codebase i.e. as opposed to a single solution. This is particularly useful when dealing with tasks like large scale refactors / refactors of widely used public interfaces such that it would span usages across solutions. I have also found it very useful when beginning investigations into issues that could be originating from parts of the codebase that I am unfamiliar with.

Examples of prompts that have been useful when used within the Visual Studio Code context:

* Multi-solution refactors for e.g.
```
REQ#001: Seal the EU ShipmentTypeLayoutBuilder<T> class and remove its inheritance of the (Shared) Shipment Type Layout Builder.
Enterprise/Product/Operations/Customs/EU/Core/GUI/JobDeclaration/Layouts/ShipmentType/ShipmentTypeLayoutBuilder.cs

REQ#002: Remove the inheritance and seal all derived classes of the EU ShipmentTypeLayoutBuilder<T> class.

// Enterprise/Product/Operations/Customs/PL/Core/GUI/JobDeclaration/Layouts/ShipmentType/ShipmentTypeLayoutBuilder.cs
// Enterprise/Product/Operations/Customs/BE/Core/GUI/JobDeclaration/ShipmentTypeUserControl/Layout/ShipmentTypeLayoutBuilder.cs
// Enterprise/Product/Operations/Customs/NL/Core/GUI/JobDeclaration/ShipmentTypeUserControl/Layout/ShipmentTypeLayoutBuilder.cs
```

* Starting investigations, particularly when dealing with automatically created defect WIs (particularly when all the information that is available is the attached issue) for e.g.
```
I am investigating an error with the following details:

Exception Description:
Developer Error: Should not be accessing a property on a deleted business object
TableName: CusSupportingInfo
Property name: CSI_Code
Business Object Type: Enterprise.Customs.ES.Business.Declaration.PreviousDocument
DataRowState: Deleted
IsDataRowInDataTable: True
Version: Default
VersionToUse: Default
PK: 1e82cc4f-0e63-4958-8096-d2ff636a0eab
CollectionListChangedSuspender index on factory: 1

Opened Forms: Enterprise.Customs.ES.GUI.JobDeclarationForm Edit (Edit Customs Declaration - B60011004)

Stack Trace:
 at System.Data.DataRow.GetDefaultRecord() 
   at System.Data.DataRow.get_Item(DataColumn column, DataRowVersion version) 
   at CargoWise.EntityFramework.BusinessObject.GetValueFromRowSafely(DataColumn column, DataRowVersion version) 
----- Exception caught and reported here -----
   at System.Environment.GetStackTrace(Exception e, Boolean needFileInfo)
   at System.Environment.get_StackTrace()
   at CargoWise.Common.ErrorReporter.ReportOnce(String key, String message, Exception exception, String[] additionalInfoFilterKeys) 
   ...

Using this information, please work out where in the codebase this issue is occuring and create a unit test that reproduces it.
```
Note that these tend to be larger / more complex compared to the Visual Studio prompts and often there is a need to iterate the 'conversation' a couple of times to ensure that Copilot is not going down the wrong rabbit hole.

## GitHub Issues

## Things to look out for

1. The same prompt can result in - usually slightly - different results from Copilot - particularly if the intended result is large. It can be useful to run a prompt multiple times and to assess and use the best result.
2. Throwing multiple requirements at Copilot at the same time can often be counter-productive and can sometimes result in Copilot ignoring latter requirements. I have found that it is often better to present requirements one at a time in the form of a back and forth conversation (i.e. moving onto the next requirement only after you are happy with what Copilot has achieved with the requirement you have given it)
3. Copilot seems to struggle when there are many (>200 files) in the single change set. Some refactors can include small / simple changes to many files and Copilot seems to not be able to cope very well with this (i.e. `apply _this_ change to ALL the relevant files in the Cargowise codebase` doesn't work very well). It might be better to do this iteratively on a section-by-section basis for e.g. if refactoring code in the Customs codebase, perhaps do this on a country-by-country basis.