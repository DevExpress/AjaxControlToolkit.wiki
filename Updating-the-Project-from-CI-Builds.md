The AJAX Control Toolkit uses [AppVeyor continuous integration system](https://ci.appveyor.com/project/dxrobot/ajaxcontroltoolkit). Every time a new commit is pushed to the repository, automated tests are run and in case of success 4 archives are generated:
* **AjaxControlToolkit**-build-_xxx_.zip
* **AjaxControlToolkit.HtmlEditor.Sanitizer**-build-_xxx_.zip
* **AjaxControlToolkit.StaticResources**-build-_xxx_.zip
* **AjaxControlToolkit.SampleSite**-build-_xxx_.zip

where _xxx_ is a build number.

You can use them to apply fixes to your project as soon as they are available, no need to wait for an official release. To do so, navigate to [the artifacts page](https://ci.appveyor.com/project/dxrobot/ajaxcontroltoolkit/branch/master/artifacts), download the archives and follow the instructions below to update your project.

### Updating the project
1. If any of the following NuGet packages are used, uninstall them: 
  * [AjaxControlToolkit](https://www.nuget.org/packages/AjaxControlToolkit), 
  * [AjaxControlToolkit.HtmlEditor.Sanitizer](https://www.nuget.org/packages/AjaxControlToolkit.HtmlEditor.Sanitizer/),
  * [AjaxControlToolkit.StaticResources](https://www.nuget.org/packages/AjaxControlToolkit.StaticResources/).
2. If no AJAX Control Toolkit NuGet packages are used, remove all AJAX Control Toolkit assembly references from the project.
3. Extract DLL files from downloaded artifacts and reference them using the “Add Reference” dialog box
4. If static resources are used in the project, perform these additional steps:
  * Delete the “Content/AjaxControlToolkit” directory from the project.
  * Delete the “Scripts/AjaxControlToolkit” directory from the project.
  * Add “Content” and “Scripts” directories from the AjaxControlToolkit.StaticResources-build-xxx.zip archive to the project.
