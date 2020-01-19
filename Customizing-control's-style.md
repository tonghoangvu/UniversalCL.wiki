_Learn how to customizing controls style_

## Global styles

In the UCL.TUThemeSet file, I defined some default style templates, such as FORM_BACK (form background), PANEL_BACK (panel background), etc. All of them belong to the TUThemeSet class. These styles are the default for the corresponding controls. By changing these global objects, the entire control will change.

In addition, in ThemeManager there is an event called OnBeforeColorLoading. This event is triggered before ThemeManager updates the theme for controls. Put all global style changes here.

```
procedure ThemeManager1.OnBeforeColorLoading(Sender: TObject)
begin
    PANEL_BACK.LightColor := clRed;
end;
```

This will change the color of all UPanels to red when the current theme is light.

## Local style

Some types of controls have properties of the TUThemeSet class, used to customize the way they display themselves without affecting other controls of the same type.

For example, the UPanel control has the BackColor: TUThemeSet property.

```
TUThemeSet = class
    Enabled: Boolean;
    Color: TColor;
    LightColor: TColor;
    DarkColor: TColor;
end;
```

The above properties will copy from the global style by default, but you can completely customize them the way you want.

Just set its Enabled child property to true, the control will ignore the global style and use custom styles to draw.



