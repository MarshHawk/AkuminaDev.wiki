# Overview
As of {Version}, the **fallbackCallback** property allows a derived widget to funnel logic through the parent widget while also retaining the ability to modify ViewModel data before rendering the Handlebars template.

# Walkthrough

***
In the following walkthrough, we'll incorporate a Video Widget that features grouped video thumbnails that open a modal window to display an embedded video. The fallbackCallback functionality will allow us to make the GetList call to Sharepoint to retrieve our data while also allowing us to inject our separate properties into the ViewModel prior to template parsing.

## Create the List
1. Create a list in Sharepoint named **VideosList_AK**
2. The list should have the following fields: [Title, Summary, Link] of type "Single Line of Text"

## Create the Widget
1. Navigate to App Manager
2. Navigate to Management Apps -> Widget Manager -> Add New
3. Name your widget "VideosWidget_AK"
4. Widget Class: Akumina.AddIn.VideosWidget_AK
5. Find the View HTML located below, copy it into a new text editor file, and save it as "VideosWidgetView.html".
6. Under Widget Views, click the plus button, and upload your newly created html file
7. Your View Name should be "default"
8. You should have the following Properties: 
9. Click "Save and Exit"
10. Find the Javascript located below, copy it into a new text editor file, and save it as "VideosWidget.js"
11. Navigate to the following path and upload the Javascript file: "Style Library/DigitalWorkplace/JS/Widgets"
12. Back to App Manager -> Widget Manager, navigate to VideosWidget_AK and edit the properties of the Widget itself. Fill in the WidgetJS fields with the path to the js file and the name "default".
12. Navigate to the Widget Instances page of your newly created widget and add a new instance with your desired Title and Description.
13. Add the widget to a page of your choosing and refresh the Widget Cache, then clear your browser cache and reload. You should see the videos widget populating with a list of videos in groups of 3 and a button below it named "View All". Clicking on that link will take you to the page of your choosing.

# How?

***

The **fallbackCallback** callback function is called after the ViewModel data is compiled and transformed but before the data is bound to the Handlebars Template. This allows us to funnel our generic functionality through the GenericListControl Widget to fetch from the list but also allows us to inject our own data, namely the View All Links value, before binding to the template.

## fallbackCallback function

The function is housed in the Widget JS to allow retrieval of Widget properties. The callback is registered as a delegate with a reference to "this" with the scope of the Widget. The function itself takes a single param: data. This param is the compiled viewmodel data with which the callback function can modify as needed and return when finished.

## VideosWidget.js

    var VideosWidget = function () {
        var _cur = this;
        this.GetPropertyValue = function (requestIn, key, defaultValue) {
            var propertyValue = "";
            for (var prop in requestIn) {
                if (key.toLowerCase() == prop.toLowerCase()) {
                    propertyValue = requestIn[prop];
                    break;
                }
            }
            return (propertyValue == undefined || propertyValue.toString().trim() == "") ? defaultValue : propertyValue;
        };
        this.SetDefaultsProperties = function (requestIn) {
            var requestOut = requestIn
            requestOut.SenderId = _cur.GetPropertyValue(requestIn, "id", "");
            requestOut.DisplayTemplateUrl = _cur.GetPropertyValue(requestIn,
                "displaytemplateurl", _cur.GetDefaultTemplateUrl());
            
            requestOut.fallbackCallback = _cur.GetPropertyValue(requestIn, "callbackmethod", _cur.VideosCallback);
            requestOut.listname = _cur.GetPropertyValue(requestIn, "listname", "");
            requestOut.isroot = _cur.GetPropertyValue(requestIn, "isroot", "false");
            requestOut.ispaging = _cur.GetPropertyValue(requestIn, "ispaging", "true");
            requestOut.callbackmethod = _cur.GetPropertyValue(requestIn, "callbackmethod", "");
            requestOut.isasynccallback = _cur.GetPropertyValue(requestIn, "isasynccallback", "false"); 
            requestOut.viewxml = _cur.GetPropertyValue(requestIn, "viewxml", 
                        "<Query>" +
                            "<OrderBy>" +
                                "<FieldRef Name='Modified' Ascending='False' />" +
                            "</OrderBy>" +
                            "<Where>" +
                            "<IsNotNull>" +
                                "<FieldRef Name='Title' />" +
                            "</IsNotNull>" +
                            "</Where>" +
                        "</Query>" +
                        "<RowLimit>9</RowLimit>");
            requestOut.viewAllLink = _cur.GetPropertyValue(requestIn, "viewalllink", "");
            requestOut.callbacktype = _cur.GetPropertyValue(requestIn, "callbacktype", "");
            requestOut.dataloadproperties = _cur.GetPropertyValue(requestIn, "dataloadproperties", "");
            requestOut.cacheinterval = _cur.GetPropertyValue(requestIn, "cacheinterval", -1);
            //requestOut.orderby = _cur.GetPropertyValue(requestIn, "orderby", "");
            requestOut.uicallbackmethod = _cur.GetPropertyValue(requestIn, "uicallbackmethod", "");        
            requestOut.selectfields = _cur.GetPropertyValue(requestIn, "selectfields", "Title,EmbedLink,Summary,AkId");        
            requestOut.Title = Akumina.Digispace.Utilities.GetPropertyValue(requestIn, "Title", "Events"); 
            requestOut.Title = Akumina.Digispace.Language.TryGetText(requestOut.Title);
            return requestOut;
        };
        this.GetDefaultTemplateUrl = function () {
            return new Akumina.Digispace.AppPart.Data().Templates.GetViewPrefix() + 
                "/Style%20Library/" + 
                Akumina.Digispace.ConfigurationContext.TemplateFolderName + 
                "/Content/Templates/VideosWidget/default.html";
        };
        //"Init" is the main function called from the framework, everything else is specific to this widget
        this.Init = function (properties) {
            _cur.properties = _cur.SetDefaultsProperties(properties);
            _cur.baseControl = new Akumina.AddIn.GenericListControlWidget();
            _cur.baseControl.Init(_cur.properties);
            //wire up events
            _cur.Prerender();
        };
        this.Prerender = function () {
            var targetDiv = _cur.properties.SenderId;
            $("#" + targetDiv).html(Akumina.Digispace.ConfigurationContext.LoadingTemplateHtml);
            //subscribe to loader completed event, this is fired at the end of the DWP page lifecycle
            //Akumina.Digispace.AppPart.Eventing.Subscribe('/loader/completed/', _cur.Render, _cur.properties.SenderId);
            //subscribe to refresh event, called by Widget Manager on DWP
            //Akumina.Digispace.AppPart.Eventing.Subscribe('/widget/updated/', _cur.RefreshWidget, _cur.properties.SenderId);

            //Akumina.Digispace.AppPart.Eventing.Subscribe('/loader/completed/', _cur.Render);
        };
                                
        this.Render = function () {
            //_cur.baseControl.Render();
        };
        this.VideosCallback = function(data){
            data.ViewAllLink = _cur.properties.viewAllLink;
            data.Groups = _cur.GetGroups(data.Items);
            return data;
        };
        this.GetGroups = function(items)
        {
            var groups = [], offset = 0,countPerGroup =3,$group;

            while ( ($group = items.slice( offset, (countPerGroup + offset) )).length ) {
                groups.push({Items:$group,Class:groups.length==0 ?"active":""});
                offset += countPerGroup;
            }            
            return groups;
        
        };
    }

    module.exports = VideosWidget;

## default.html
    {{debug}}

    {{#if Loading}}

    {{else}}
    <section class="video-section background--style-e">
        <div class="container">
            <div class="row">
                <h2 class="section-title font--light">{{translate "Custom.typeaheadvideos"}}</h2>
                <div id="videoCarousel" class="video-carousel carousel slide carousel--style-a text-center mobile-carousel mobile-carousel--three" data-ride="carousel" data-interval="false">
                    <div class="carousel-inner">
                        {{#Groups}}
                        <div class="carousel-item active">
                            <div class="card-group">
                                {{#Items}}

                                <div {{#if AkId}}id="video-card-{{AkId}}"{{/if}} class="card mx-3 text-left">
                                    <div class="video-card" data-toggle="modal" data-target="#videoModal1-{{AkId}}">
                                        <div class="card-container image-container" style="background-image:url('{{SiteContext "RootSiteUrl"}}/Style%20Library/DigitalWorkplace/img/Rollup (x2).png');">
                                            <i class="play-icon"><img src="{{SiteContext "RootSiteUrl"}}/Style%20Library/DigitalWorkPlace/images/icons/main_icn_Play_circle_white_02.png" /></i>
                                            <div class="card-img" style="background-image:url('{{SiteContext "RootSiteUrl"}}/Style%20Library/DigitalWorkplace/img/Rollup (x2).png');" alt="Card image cap">&nbsp;</div>
                                        </div>
                                        <div class="card-body">
                                            <div class="card-body--top">
                                                <h4 class="card-title">
                                                    <span class="card-title--container">
                                                        <span class="card-title--text">{{Title}}</span>
                                                        <span>
                                                            <svg class="icon-angle-right icon-20" enable-background="new 0 0 192 192"height=144.0808 id=ICON version=1.1 viewBox="0 0 76.040237 144.0808"width=76.040237 x=0px xml:space=preserve xmlns=http://www.w3.org/2000/svg xmlns:cc=http://creativecommons.org/ns# xmlns:dc=http://purl.org/dc/elements/1.1/ xmlns:rdf=http://www.w3.org/1999/02/22-rdf-syntax-ns# xmlns:svg=http://www.w3.org/2000/svg y=0px><metadata id=metadata10><rdf:RDF><cc:Work rdf:about=""><dc:format>image/svg+xml</dc:format><dc:type rdf:resource=http://purl.org/dc/dcmitype/StillImage /></cc:Work></rdf:RDF></metadata><defs id=defs8 /><g id=Chevron_x5F_right transform=translate(-57.959599,-23.959599)><g id=Chevron_x5F_down><polyline id=XMLID_1_ points="    62,28 130,96 62,164   "stroke-miterlimit=10 style=fill:none;stroke:#d0021b;stroke-width:8;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:10 /></g></g></svg>
                                                        </span>
                                                    </span>
                                                </h4>
                                            </div>
                                            <div class="card-body--bottom">
                                                <p class="card-text">{{Summary}}</p>
                                            </div>
                                        </div>
                                    </div>
                                </div>

                            {{/Items}}
                            </div>
                        </div>
                        {{/Groups}}
                    </div>
                    <!-- video modals-->
                    <div class="video-modals">
                        <!--modal 1-->
                        {{#Items}}
                        <div class="modal" id="videoModal1-{{AkId}}" tabindex="-1" role="dialog" aria-labelledby="videoModal1Label" aria-hidden="true">
                            <div class="modal-dialog" role="document">
                                <div class="modal-content">
                                    <div class="modal-header">
                                        <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                                            <span aria-hidden="true">&times;</span>
                                        </button>
                                    </div>
                                    <div class="modal-body">
                                        <div class="modal-container">
                                            {{{EmbedLink}}}
                                        </div>
                                    </div>
                                    <div class="modal-footer">
                                        <h5 class="modal-title" id="videoModal1Label">{{Title}}</h5>
                                        <div class="d-flex text-center social-media--link" onclick="share()">
                                            <img src="{{SiteContext "RootSiteUrl"}}/Style%20Library/DigitalWorkplace/Images/icons/icon-share-facebook--black_36x36.jpg">
                                            <span>{{translate "Custom.shareworkplace"}}</span>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                        {{/Items}}
                    </div>
                    <a class="carousel-control-prev" href="#videoCarousel" role="button" data-slide="prev" style="display:none;">
                        <span>
                            <svg class="icon-angle-left icon-18"
                                enable-background="new 0 0 192 192" height="144.0808" id="ICON" version="1.1"
                                viewBox="0 0 76.040237 144.0808" width="76.040237" x="0px" xml:space="preserve"
                                xmlns="http://www.w3.org/2000/svg" xmlns:cc="http://creativecommons.org/ns#"
                                xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
                                xmlns:svg="http://www.w3.org/2000/svg" y="0px">
                                <metadata id="metadata10">
                                    <rdf:rdf>
                                        <cc:work rdf:about="">
                                            <dc:format>image/svg+xml</dc:format>
                                            <dc:type rdf:resource="http://purl.org/dc/dcmitype/StillImage"></dc:type>
                                        </cc:work>
                                    </rdf:rdf>
                                </metadata>
                                <defs id="defs8"></defs>
                                <g id="Chevron_x5F_left" transform="translate(-58.000166,-23.959599)">
                                    <g id="Chevron_x5F_down">
                                        <polyline id="XMLID_1_" points="    130,164 62,96 130,28   "
                                            stroke-miterlimit="10" style="fill:none;stroke:#000;stroke-width:8;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:10"></polyline>
                                    </g>
                                </g>
                            </svg>
                        </span>
                        <span class="sr-only">{{translate "search.previous"}}</span>
                    </a>
                    <a class="carousel-control-next" href="#videoCarousel" role="button" data-slide="next">
                        <span>
                            <svg class="icon-angle-right icon-18"
                                enable-background="new 0 0 192 192" height="144.0808" id="ICON" version="1.1"
                                viewBox="0 0 76.040237 144.0808" width="76.040237" x="0px" xml:space="preserve"
                                xmlns="http://www.w3.org/2000/svg" xmlns:cc="http://creativecommons.org/ns#"
                                xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
                                xmlns:svg="http://www.w3.org/2000/svg" y="0px">
                                <metadata id="metadata10">
                                    <rdf:rdf>
                                        <cc:work rdf:about="">
                                            <dc:format>image/svg+xml</dc:format>
                                            <dc:type rdf:resource="http://purl.org/dc/dcmitype/StillImage"></dc:type>
                                        </cc:work>
                                    </rdf:rdf>
                                </metadata>
                                <defs id="defs8"></defs>
                                <g id="Chevron_x5F_right" transform="translate(-57.959599,-23.959599)">
                                    <g id="Chevron_x5F_down">
                                        <polyline id="XMLID_1_" points="    62,28 130,96 62,164   "
                                            stroke-miterlimit="10" style="fill:none;stroke:#000;stroke-width:8;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:10"></polyline>
                                    </g>
                                </g>
                            </svg>
                        </span>
                        <span class="sr-only">{{translate "search.next"}}</span>
                    </a>
                    <ol class="carousel-indicators carousel-indicators--style-a">
                        <li class="active" data-target="#videoCarousel" data-slide-to="0" id="ellipses-1"></li>
                        <li data-target="#videoCarousel" data-slide-to="1" class="" id="ellipses-2"></li>
                        <li data-target="#videoCarousel" data-slide-to="2" class="" id="ellipses-3"></li>
                    </ol>

                </div>
                <div class="col cta-button text-center">
                    <a class="arrow-link" href="{{ViewAllLink}}">
                        <button type="button" class="btn btn-primary btn-lg btn-std btn-dark-gray btn-dark-gray--lt">{{translate "Custom.seeallvideos"}}</button>
                    </a>
                </div>
            </div>
        </div>
    </section>
    <!-- end video -->
    {{/if}}


**This page is still under construction. Revisions will be made in the future.**