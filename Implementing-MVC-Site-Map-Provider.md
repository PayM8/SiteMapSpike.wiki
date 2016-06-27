## Background
MVCSiteMapProvider is a tool that provides flexible menus, breadcrumbs trails and SEO features for an ASP .NET MVC website.

The plugin supports MVC 2 - 5 and is extensible by supporting various common DI frameworks including Unity.

https://github.com/maartenba/MvcSiteMapProvider.

## Installing the package.

First thing, you need to add MVCSiteMapProvider via Nuget into your project. You need to select the right version that supports your ASP. NET infrastructure (MVC3,4 or 5) and if you are using DI you need to select the correct version with the right package (Ninject, Unity or structureMap).

So for an MVC5 application with Unity you'd install the "MvcSiteMapProvider.MVC5.DI.Unity.Module" package that will bootstrap the necessary Unity configuration for MVCSiteMapProvider and you can easily hook it up into your existing DI setup readme.txt provides a comprehensive guidance into doing just that.

After setup, the first and most important entry into the sitemap is the sitemap itself: the MVC.SiteMap file which is an xml menu descriptor that the nuget package will install to the root of your project.

Wiring up MVCSiteMapProvider into the application and DI

To get MVCSiteMapProvider working, we need to wire up a few things in the Global.asax Application_Start funtion.
	1. Setup DI
	2. Wire up "Code as Configuration" DI container extension.
	3. Configure the sitemap SiteMapLoader (ISiteMapLoader).
	4. Setup a sitemap validator (optional) 


var container = new UnityContainer();
container.AddNewExtension<MvcSiteMapProviderContainerExtension>();
SiteMaps.Loader = container.Resolve<ISiteMapLoader>();
var validator = container.Resolve<ISiteMapXmlValidator>();
validator.ValidateXml(HostingEnvironment.MapPath("~/Mvc.sitemap"));

We also need to ensure that we have these entries on our web.config, app settings section.
<add key="MvcSiteMapProvider_IncludeAssembliesForScan" value="SiteMapSpike" />
<add key="MvcSiteMapProvider_UseExternalDIContainer" value="true" />
<add key="MvcSiteMapProvider_ScanAssembliesForSiteMapNodes" value="true" />
First and last line, indicates to MvcSiteMapProvider which assemblies to scan for implementations, and the value here indicates an assembly name.
Second line instructs MvcSiteMapProvider to use an external DI and the expectation would be that all configurations will be from an external configurator and not in the web.config as in the simple basic implementation. We'll get to that later.

The Menu (Mvc.sitemap) file. 
It’s a very basic Xml structure that defines the menu and its hierarchy on a basic level, each node entry is defined as an element 
<mvcSiteMapNode title="Home" controller="Home" action="Index">
Although many attributes can be added including custom ones. 

<mvcSiteMapNode title="Home" controller="Home" action="Index">
    <mvcSiteMapNode title="Warehouses" controller="Warehouse" action="Index">
      <mvcSiteMapNode title="Warehouse" controller="Warehouse" action="Detail" preservedRouteParameters="WarehouseId">
        <mvcSiteMapNode title="Products" controller="Products" action="Index" preservedRouteParameters="WarehouseId">
          <mvcSiteMapNode title="Product" controller="Products" action="Detail" preservedRouteParameters="WarehouseId,productId"/>
        </mvcSiteMapNode>
      </mvcSiteMapNode>
    </mvcSiteMapNode>
  </mvcSiteMapNode>
</mvcSiteMap>


Each MvcSiteMapProvider element: defines
title: defines menu title, also used for breadcrumb textcontroller: MVC Controlleraction: MVC Action

After adding nodes for all your menus items, there is one little thing we need to configure on menus to make sure our main menu does not contain all the entries in one tree but we still want our breadcrumbs to have information about all possible navigational points. That's just makes it look nasty! 

First we implement our custom node Visibility Provider, we can implement the  ISiteMapNodeVisibilityProvider or SiteMapNodeVisibilityProviderBase . I find it easy to implement the abstract class as it gives us a good base to focus on, but implementing the interface is not difficult either.

And the implementation can be as easy as: 

  public class NodeVisibilityProvider : SiteMapNodeVisibilityProviderBase
    {
        public override bool IsVisible(ISiteMapNode node, IDictionary<string, object> sourceMetadata)
        {
            if (!node.Attributes.ContainsKey("visibility"))
            {
                return true;
            }
 
            if (!sourceMetadata.ContainsKey("HtmlHelper"))
            {
                return true;
            }
 
            var source = sourceMetadata["HtmlHelper"].ToString();
            string visibility = node.Attributes["visibility"].ToString();
            visibility = visibility.Trim();
 
            switch (source)
            {
                case "MvcSiteMapProvider.Web.Html.MenuHelper":
                    return visibility.Contains("SiteMapHelper");
                case "MvcSiteMapProvider.Web.Html.SiteMapPathHelper":
                    return visibility.Contains("SiteMapPathHelper");
                default:
                    return true;
            }
 
 
        }
    }

Then next we need to register this implementation and inform the MvcSiteMapProvider to use it in determining a nodes visibility. We do this inside the MvcSiteMapProviderContainerExtension.cs in DI (remember we've registered this class to our DI container in the Global.asax file).


 this.Container.RegisterType<ISiteMapNodeVisibilityProviderStrategy, SiteMapNodeVisibilityProviderStrategy>(new InjectionConstructor(
    new ResolvedArrayParameter<ISiteMapNodeVisibilityProvider>(this.Container.ResolveAll<ISiteMapNodeVisibilityProvider>().ToArray()),
    new InjectionParameter<string>("SiteMapSpike.Extensions.NodeVisibilityProvider, SiteMapSpike")
));

Now we can add the visibility attribute to each menu element as 

<mvcSiteMapNode title="Warehouses" controller="Warehouse" action="Index" visibility="SiteMapHelper,SiteMapPathHelper">

In a nutshell this tells the custom implementation that this node is to be visible on either the SiteMapHelper (Menu) or SiteMapPathHelper (Breadcrumbs).

 Node we can add as many attributes as we like into an entry and read it through the nodes attributes  dictionary. 

