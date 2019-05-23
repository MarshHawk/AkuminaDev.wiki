# Custom Site Definition XML
We use xml files throughout our SampleSite to provide information about our site to the Deployment App. Here we will go into detail about customizing them.

### ContentTypes.xml
We define the Content Types we want added to our site in the ContentTypes.xml file within the ContentTypes folder. Below is a sample ContentTypes.xml

```xml
<lists>
	<ContentType ID="0x01200200C25A08D46BE4487A86080142FBFED933" Name="AkuminaDiscussionBoardContentType" Group="Akumina Content Types" Description="Akumina Discussion Board Content Type" Inherits="TRUE" Version="0">
		<FieldRefs >
			<Field ID="{A6828C7D-6754-449A-AB5F-07105080D991}" Name="AttachmentLinks" Type="Note" DisplayName="AttachmentLinks" Group="Akumina Content Types" Required="FALSE" ShowInEditForm="TRUE" ShowInNewForm="TRUE" />
			<Field ID="{2D33BCF0-F6B2-453D-97CD-BD3268967983}" Name="ConfirmArchive" Type="Boolean" DisplayName="ConfirmArchive" Group="Akumina Content Types" Required="FALSE" ShowInEditForm="TRUE" ShowInNewForm="TRUE" />      
		</FieldRefs>
	</ContentType>
</lists>
```
Within the ContentType tag we have multiple attributes of note. The ID attribute is not only the unique identifier for the content type, but it the starting digits are a direct reference to a parent content type. In this case, we are inheriting from 0x012002, which is the SharePoint Discussion content type. The additional digits are random and are used for unique identification. The Name attribute designates the name of the content type. The Group attribute designates the group that the content type belongs to. The Description attribute designates the description associated with the content type. The Inherits attribute designates whether the content type inherits fields from its parent content type. The Version attribute designates the version number.

We nest the fields we are assigning to the content type within the FieldRefs tag. Each individual field is declared with a  Field tag and its attributes determine its properties. The ID attribute is a unique guid we assign to the field for identification. The Name attribute designates the internal name of the field. The Type designates the data type that we are assigning to the field. For more info on data types see the ListDefinitions section. The DisplayName attribute designates the name that will appear in the content type view in SharePoint. The Group attribute designates the group we are assigning the field to. The Required field designates whether or not SharePoint will require data to be entered into that field when an item is created in a list inheriting this content type. The ShowInEditForm attribute designates whether or not the field will appear when we edit list items in a list that inherits this content type. The ShowInNewForm designates whether or not the field will appear when we create new list items in a list that inherits this content type. The Fields will be stored as site columns underneath their assigned group.

### Lists.xml
We define the lists we want added to the site in the Lists.xml file within the ListDefinitions folder. Below is a sample Lists.xml file
```xml
<lists>
	<list name="SampleList_AK" templateID="104" contentType="Akumina Sample Type" Enforce="TRUE" noCrawl="TRUE">
		<Field Name="Start_x0020_Date"  DisplayName="Start Date" Type="DateTime" Required="TRUE">
			<Default>[today]</Default>
		</Field>
		<Field Name="AnnouncementTitle"  DisplayName="AnnouncementTitle" Type="Text"  Required="TRUE" />
		<Field Name="Image" DisplayName="Image" Type="URL" Format="Image" Required="FALSE" />
		<Data>
			<Rows>
				<Row>
				  <Field Name="Title">Rogers, Sherk and Maffei taps new leadership in Nashua</Field>
				  <Field Name="AnnouncementTitle">Akumina taps new leadership in Nashua</Field>         
				  <Field Name="Image">{SiteUrl}/Images_AK/Office.jpg</Field>
				  <Field Name="Start_x0020_Date">8/22/2016</Field>
				</Row>      	
			</Rows>
		</Data>
	</list>
</lists>
```
In the sample we define one list. Within the list tag, the name attribute is the name of the SharePoint list to be created. The templateID property value is the list template used, in this case it is an announcement list (104). All list ids can be found at https://msdn.microsoft.com/en-us/library/microsoft.sharepoint.splisttemplatetype.aspx. The contentType attribute specifies the content type the list inherits from. If the list has a content type, it add the content type’s columns to the list. The Enforce attribute determines whether or not the Title field within the list must have unique values. The noCrawl attribute sets the NoCrawl property of the list.
```xml
<list name="SampleList_AK" templateID="104" contentType="Akumina Sample Type" Enforce="TRUE" noCrawl="TRUE">
```
When we define fields we have multiple attributes to take into account. The Name attribute is what the field will be referred to internally, we will use the Name when adding data to the field. The DisplayName attribute is the name of the field will be in the List View. The Type attribute is the datatype of the field. The Required attribute is whether or not the field requires data when a new list item is created. A default value can be assigned to the field by included the <Default> tag. All list attributes can be found at https://msdn.microsoft.com/en-us/library/office/aa979575.aspx.

```xml
<Field Name="Start_x0020_Date"  DisplayName="Start Date" Type="DateTime" Required="TRUE">
	<Default>[today]</Default>
</Field>
```

We define default data within the <Data><Rows> tags. Each list item will be nested within a <Row> tag and data will be added to the necessary fields. When adding a data to a field we reference the field by its Name attribute.

```xml
<Data>
	<Rows>
		<Row>
		  <Field Name="Title">Rogers, Sherk and Maffei taps new leadership in Nashua</Field>
		  <Field Name="AnnouncementTitle">Akumina taps new leadership in Nashua</Field>         
		  <Field Name="Image">{SiteUrl}/Images_AK/Office.jpg</Field>
		  <Field Name="Start_x0020_Date">8/22/2016</Field>
		</Row>      	
	</Rows>
</Data>
```

Note how we also use the **{SiteUrl}** token within one of our fields values above. The **{SiteUrl}** token is replaced with the SharePoint site url when we deploy our lists. We will go into our supported tokens in more detail within the Supported Tokens section.

### Update.xml
The Update.xml indicates items that need to be updated or provisioned within lists after the initial list provisioning. The Update.xml file should be stored within the ListDefinitions folder. The xml format is essentially the same as the List.xml with a couple exceptions. The Update attribute within the row tag designates if the item should be overwritten if it already exists within the list. We also will only designate data within the Update.xml, no additional lists or columns to lists can be defined in here. An example Update.xml is shown below.

```xml
<lists>
  <list name="Forms_AK">
    <Data>
      <Rows>
        <Row Update ="FALSE">
          <Field Name="Title">IT Request</Field>
          <Field Name="SiteId">{SiteId}</Field>
          <Field Name="ReferenceList">ITRequestAK</Field>
          <Field Name="ColumnOrder">first,last,email,location,service-category,comments</Field>
          <Field Name="FormDescription">IT Request description</Field>
          <Field Name="ReferenceListId">{ReferenceListId:ITRequestAK}</Field>
         </Row>
      </Rows>
    </Data>
  </list>
</lists>
```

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