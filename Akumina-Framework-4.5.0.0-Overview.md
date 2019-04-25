## New Features - Anchor Items
### Page (Experience) Builder
Added more functionality around building pages through the use of the VirtualPageWidget

<img src="https://akuminadownloads.blob.core.windows.net/wiki/AkuminaDev/AnchorPageBuilder.png" width="600">

### Persona Builder
New App Manager Management App added - Friendly UI for Business users to group users based on AD attributes or another data source, people sync updates required as this grouping happens in the background automatically for quick retrieval on the front end

<img src="https://akuminadownloads.blob.core.windows.net/wiki/AkuminaDev/AnchorPersonaBuilderNew.png" width="600">

### Impersonator
UserContext swapping, allows manipulation of the UserContext via this UI which enables navigation of the site with a "Mock" UserContext to see what the site would like through the eyes of another user (Does not bypass permission model)

<img src="https://akuminadownloads.blob.core.windows.net/wiki/AkuminaDev/AnchorImpersonatorNew.PNG" width="600">

## Other Updates

### 3 Widget updates
* VirtualPageWidget added (React)
* TrayWidget updated (React)
* PageListingWidget added

### Configuration Context


### New Debug Panel Options

<img src="https://akuminadownloads.blob.core.windows.net/wiki/AkuminaDev/DebuggerNew.png" width="600">

* Connector Call Count added to debugger - shows request count to service hub
* Views In Use Tab added - helpful for determining which views are being loaded by the widgets on the page
* Personas Tab added
  * User Personas - shows currently logged in users personas (or impersonated personas in impersonation mode)
  * All Personas - shows all registered personas within App Manager
  * Persona Enabled Lists - indicated which Sharepoint Lists have Persona filtering enabled
* Performance Tab updates
  * General - overall load times as indicated by the browser / framework
  * Page Lifecycle - added TYPE categorization for steps, distinguish between core, shipped and custom
  * Mark and Measure - new interface for diagnosis Add Mark API calls - great for troubleshooting data calls. More information on the [Mark and Measure](https://github.com/akumina/AkuminaDev/wiki/Measuring-Performance-With-Mark-and-Measure) feature

    <img src="https://akuminadownloads.blob.core.windows.net/wiki/AkuminaDev/MarkAndMeasure.PNG" width="650">

* Renamed Page LifeCycle Tab to CONSTANTS which accurately better reflects its pupose
* Widgets On Page - Updated to show page specific instance properties


