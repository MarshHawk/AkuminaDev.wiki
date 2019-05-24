# Custom Site Definition XML
We use xml files throughout our SampleSite to provide information about our site to the Deployment App. Here we will go into detail about customizing them.

### ContentTypes.xml
We define the Content Types we want added to our site in the ContentTypes.xml file within the ContentTypes folder. Sample of the ContentTypes folder https://github.com/akumina/AkuminaDev/wiki/Site-Package:-ContentTypes-Folder

### Lists.xml
We define the lists we want added to the site in the Lists.xml file within the ListDefinitions folder. Sample of the ListDefinitions folder https://github.com/akumina/AkuminaDev/wiki/Site-Package:-ListDefinitions-Folder

### pages.xml
The PageContent folder will contain the pages.xml file. The pages.xml file contains the markup that will be deployed to the pages by the AddControlsToPages.cs step. A sample pages.xml file is listed below.
```xml
<pages xmlns:ak="http://www.w3.org/ak">
  <page name="Home.aspx">
	<zone name="WebPartZone1">
		<contenteditor>
        <h2>Sample home page</h2>
		</contenteditor>
	</zone>
	<zone name="WebPartZone2">
		<contenteditor>
      <div class="ak-controls ak-genericlist-widget" id="{{NewGuid}}" ak:listname="" ak:displaytemplateurl="{{SiteUrl}}/Style Library/digitalworkplace/Content/Templates/GenericList/DepartmentList.html" ak:callbackmethod="ShowDepartmentItems" ak:callbacktype="customdataload"> </div>
		</contenteditor>
	</zone>
  </page>
</pages>
```

We designate which page that we’re adding content to with the name attribute of the pages tag. This name must correspond to the name of a page we are provisioning. 
We designate the webpart zone that we want the content deployed to with the name attribute of the zone tag. The name must correspond to the name of the WebPartZone within the page layout that the page inherits from.
The contenteditor tag signifies that we want the Content Editor webpart xml deployed to the page. Any content within the contenteditor tag will be added as inner markup to the Content editor webpart. Content can be simple markup as shown below:
```html
<h2>Sample home page</h2>
```
Or it can be an Akumina widget
```html
<div id="b29505be-b6b4-4eda-af32-7bc2d93d0020" class="ak-widget" rel="HomePage-DeptNews"></div>
```
Additionaly, multiple Content Editor Web Parts can be placed within the same WebPartZone
```xml
<zone name="WebPartZone1">
	<contenteditor>
		  <h2>Sample Multiple Content Editors</h2>
	</contenteditor>	
	<contenteditor>
		  <div id="b29505be-b6b4-4eda-af32-7bc2d93d0020" class="ak-widget" rel="HomePage-DeptNews"></div>
	</contenteditor>
</zone>
```

### PageLayouts – Elements.xml
When we add new .aspx files to the PageLayouts folder, we need to customize the Elements.xml file, which informs the Deployment Manager App of what layouts to deploy. Below is a sample Elements.xml file.
```xml
<pagelayouts>
  <pagelayout name="DigitalWorkspace1ColumnPageLayout.aspx" folder="" title="Digital   Workspace 1 Column Page Layout" publishingAssociatedContentType=";#AkuminaIgnite;#0x010100C568DB52D9D0A14D9B2FDCC96666E9F2007948130EC3DB064584E219954237AF39002C646921DEB14195B1E318F903889C55;#" />
  <pagelayout name="DigitalWorkspace2ColumnLeftPageLayout.aspx" folder="" title="Digital Workspace 2 Column Left Page Layout" publishingAssociatedContentType=";#AkuminaIgnite;#0x010100C568DB52D9D0A14D9B2FDCC96666E9F2007948130EC3DB064584E219954237AF39002C646921DEB14195B1E318F903889C55;#" />
  <pagelayout name="DigitalWorkspaceDashboardPageLayout.aspx" folder="" title="Digital Workspace Dashboard Layout" publishingAssociatedContentType=";#AkuminaIgnite;#0x010100C568DB52D9D0A14D9B2FDCC96666E9F2007948130EC3DB064584E219954237AF39002C646921DEB14195B1E318F903889C55;#" />
</pagelayouts>
```
We define a page layout and its properties within the page layout tag. The name attribute is the file name of the page layout file, ie DigitalWorkspace1ColumnPageLayout.aspx. The title attribute is the display name, ie Digital Workspace 1 Column Page Layout. The folder attribute indicates the folder that the layout is stored in within the Masterpage Gallery. The publishingAssociatedContentType is the content type associated with the page layout. The value set to this attribute must be of the following format:
```xml
=";#<ContentTypeName>;#<ContentTypeId>;#"
```
The ContentTypeId will be in hexadecimal format.
However, we automatically create the AkuminaIgnite page layout content type with the AddPageLayouts.cs step, so assigning the publishingAssociatedContentType of new page layouts to be AkuminaIgnite will work just fine.
```xml
publishingAssociatedContentType=";#AkuminaIgnite;#0x010100C568DB52D9D0A14D9B2FDCC96666E9F2007948130EC3DB064584E219954237AF39002C646921DEB14195B1E318F903889C55;#"
```
After we add a new page layout to the file we need to add an associated entry to the Elements.xml file. For example, if we add the layout SampleLayout.aspx we will add the following entry to our Elements.xml.
```xml
<pagelayout name="SampleLayout.aspx" folder="" title="Sample Page Layout" publishingAssociatedContentType=";#AkuminaIgnite;#0x010100C568DB52D9D0A14D9B2FDCC96666E9F2007948130EC3DB064584E219954237AF39002C646921DEB14195B1E318F903889C55;#" />
```

### Pages – Elements.xml
The Pages folder contains an Elements.xml file that designates that pages that are deployed to the Pages Library. An example Elements.xml file that adds 3 pages to the site is shown below:
```xml
<pages>
  <page name="CompanyCalendar.aspx" layout="DigitalWorkspace1ColumnPageLayout.aspx" title="Company Calendar Page"/>
  <page name="Dashboard.aspx" layout="DigitalWorkspaceDashboardPageLayout.aspx" title="My Dashboard Page"/>
  <page name="Departments.aspx" layout="DigitalWorkspace1ColumnPageLayout.aspx" title="Department Listing Page"/>
</pages>
```

A Page is defined within the page tag. The name attribute is the file name of the page (this will be a aspx file). The layout attribute is the page layout that the page is inheriting. The title attribute is the display name. Now if we wanted to create a Sample.aspx page using our SampleLayout.aspx described in the previous section, we would add the following entry to our Elements.xml
```xml
<page name="Sample.aspx" layout="SampleLayout.aspx" title="Sample Page"/>
```

## References
To learn how to leverage the Deployment Manager SDK see the following articles:
* [Overview](https://github.com/akumina/AkuminaTraining/wiki/Deployment-Manager:-Overview)
* [Adding A Custom Site Definition](https://github.com/akumina/AkuminaTraining/wiki/Deployment-Manager:-Adding-A-Custom-Site-Definition)
* [Core Step Classes](https://github.com/akumina/AkuminaTraining/wiki/Deployment-Manager:-Core-Step-Classes)
* [Custom Site Definition Components](https://github.com/akumina/AkuminaTraining/wiki/Deployment-Manager:-Custom-Site-Definition-Components)
* [Custom Subsite Definitions](https://github.com/akumina/AkuminaTraining/wiki/Deployment-Manager:-Custom-Subsite-Definitions)
* [Sample Step Code](https://github.com/akumina/AkuminaTraining/wiki/Deployment-Manager:-Sample-Step-Code)
* [Supported Tokens](https://github.com/akumina/AkuminaTraining/wiki/Deployment-Manager:-Supported-Tokens)