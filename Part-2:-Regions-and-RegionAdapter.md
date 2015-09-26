The user interface (UI) of a modular application is composed from loosely coupled visual components that are typically contained in the Prism modules. To compose the UI an architecture is needed to create the layout composed of loosely coupled visual elements generated at run time. For this the Prism library provides the so called Regions and the RegionManager.

A region is a class that implements the _IRegion_ interface. The term region represents a container that can hold dynamic data that is presented in a UI. A region allows the Prism Library to place dynamic content contained in modules in predefined placeholders in a UI container. Regions can hold any type of UI content. A module can contain UI content presented as a user control, a data type that is associated with a data template, a custom control, or any combination of these. This lets you define the appearance for the UI areas and then have modules place content in these predetermined areas. 

A region can contain zero or more items. Depending on the type of host control the region is managing, one or more of the items could be visible. For example, a ContentControl can display only a single object. However, the region in which it is located can contain many items, and an ItemsControl can display multiple items. This allows each item in the region to be visible in the UI.

The **RegionManager** class is responsible for creating and maintaining a collection of regions for the host controls. The RegionManager uses a control-specific adapter that associates a new region with the host control. The following illustration shows the relationship between the region, control, and adapter set up by the **RegionManager**. Here you can see the relationships (picture taken from here: [https://msdn.microsoft.com/en-us/library/ff921098(v=pandp.40).aspx#sec11](https://msdn.microsoft.com/en-us/library/ff921098(v=pandp.40).aspx#sec11))

![Region, control, and adapter relationship](http://csharp-blog.de/wp-content/uploads/2015/09/PrismMahAppsSample_07.png)

So now enough of the the theory let's have a look at the sample application. In the sample application the following regions exists:

![MainDialog with regions](http://csharp-blog.de/wp-content/uploads/2015/09/PrismMahAppsSample_MainDialog.png)

## Definition of Regions

The **RegionManager** can create regions in code or in XAML. The **RegionManager.RegionName** attached property is used to create a region in XAML by applying the attached property to the host control. In the sample application we use both methods.

### XAML-Declaration of Regions

### CodeBehind-Declaration of Regions

