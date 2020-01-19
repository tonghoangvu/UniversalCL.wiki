_Learn how to customizing controls style_

## Global styles
In the UCL.TUThemeSet file, I defined some default style templates, such as FORM_BACK (form background), PANEL_BACK (panel background), etc. All of them belong to the TUThemeSet class. These styles are the default for the corresponding controls. By changing these global objects, the entire control will change.
In addition, in ThemeManager there is an event called OnBeforeColorLoading. This event is triggered before ThemeManager updates the theme for controls.
Put all global style changes here.
Ex:
```
procedure ThemeManager1.OnBeforeColorLoading(Sender: TObject)
begin
    PANEL_BACK.LightColor := clRed;
end;
```
This will change the color of all UPanels to red when the current theme is light.