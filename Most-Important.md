# The most important tools

## Tools.[TimeSpanFormattable](http://dzonny.cz/tools/html/T_Tools_TimeSpanFormattable.htm)
* Have you ever wondered why System.TimeSpan does not support formatting like Int32 or Date? This structure supports plenty of rich formatting.
* See [TimeSpanFormattable.ToString](http://dzonny.cz/tools/html/M_Tools_TimeSpanFormattable_ToString_1.htm).

## Tools.CollectionsT.GenericT.[ListWithEvents`1](http://dzonny.cz/tools/html/T_Tools_CollectionsT_GenericT_ListWithEvents_1.htm)
* List collection class that reports events wheever item is added/removed or replaced.
* Additionally supports reporting of chnges inside items it the item supports IReportsChange

## Localizable attributes
* There are CategoryAttribute, DefaultValueAttribute, DescriptionAttribute and DisplayNameAttribute attribute classes in the System.ComponentModel namespace. But those classes does not support localization of values.
* There are [LCategoryAttribute](http://dzonny.cz/tools/html/T_Tools_ComponentModelT_LCategoryAttribute.htm), [LDefaultValueAttribute](http://dzonny.cz/tools/html/T_Tools_ComponentModelT_LDefaultValueAttribute.htm), [LDescriptionAttribute](http://dzonny.cz/tools/html/T_Tools_ComponentModelT_LDescriptionAttribute.htm) and [LDisplayNameAttribute](http://dzonny.cz/tools/html/T_Tools_ComponentModelT_LDisplayNameAttribute.htm) classes in the Tools.ComponentModelT namespace that supports localization - simply via resources.

## Tools.DrawingT.[MetadataT](http://dzonny.cz/tools/html/N_Tools_DrawingT_MetadataT.htm)
* Contains classes for reading and manipulating IPTC and Exif metadata

## Tools.WindowsT.IndependentT.[MessageBox](http://dzonny.cz/tools/html/T_Tools_WindowsT_IndependentT_MessageBox.htm)
* Implements platform-independent abstract message box.
* Contains default WinForms implementation that is much more customizable than System.Windows.Forms.MessageBox

## Tools.WindowsT.[Win32Window](http://dzonny.cz/tools/html/T_Tools_WindowsT_NativeT_Win32Window.htm)
* Implements methods for manipulating unmanaged windows
* You can use this class e.g. to manipulate windows of other (even unmanaged) applications.

## Tools.WindowsT.WPF.ControlsT.[NumericUpDown](http://dzonny.cz/tools/html/T_Tools_WindowsT_WPF_ControlsT_NumericUpDown.htm)
* Implements NumericUpDown for Windows Presentation Foundation

## Tools.WindowsT.FormsT.[KeyWordsEditor](http://dzonny.cz/tools/html/T_Tools_WindowsT_FormsT_KeyWordsEditor.htm)
* Advanced key words editor. Supports synonyms, autocomplete and persisting its settings.

## Tools.WindowsT.FormsT.[LinkLabel](http://dzonny.cz/tools/html/T_Tools_WindowsT_FormsT_LinkLabel.htm)
* LinkLabel with better design-time support

## Tools.XmlT.XPathT.[XPathObjectNavigator](http://dzonny.cz/tools/html/T_Tools_XmlT_XPathT_XPathObjectNavigator.htm)
* Wraps any object as XPathNavigator, so it can be passed to XSLT environment.

## Tools.IOt.[ShellLink](http://dzonny.cz/tools/html/T_Tools_IOt_ShellLink.htm)
* Wraps Win32 API used to create and manipulate shell links (the *.lnk files)

## Tools.[DevicesT](http://dzonny.cz/tools/html/N_Tools_DevicesT.htm)
* Contains classes for installing low-level keyboard and message hooks
* Wrapper around [Raw Input API](http://msdn.microsoft.com/en-us/library/ms645536(VS.85).aspx)
* Support for Windows Media Center Remote

## Tools.[TotalCommanderT](http://dzonny.cz/tools/html/N_Tools_TotalCommanderT.htm)
* Contains classes to derive from in order to create Total Commander plugin
* Contains Total Commander Plugin Builder tool that can build Total Commander plugin(s) from assembly

## Tools.StringFormatting
* Contains methods for string formatting and escaping

See [full documentation](http://dzonny.cz/tools/index.aspx)