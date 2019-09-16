## Create new .gui file

in `resources>views`, create a new .gui file (you can just duplicate an existing one and use it as a template)

Change the `<svg id = "choose your custom id"` in the top line. You will use this to identify the question you are asking

I have already created templates for the buttons which can be found in `resources>components`. This can be used to support the design of your screen

You can simply import one of these templates using the `<use>` command. Afterwards use `<set>` to change the colour, icons, text etc.


## Design the icons

Create your custom icons using an editor of your choice. The icons must be saved as png's for now. We still haven't got SVG's working correctly for some odd reason.

The icons are imported using `<set href="image" attributeName="href" to="images/icons/prefer_dimmer.png"/>` for example


## Link to `index.gui`

open both `index.gui`, and `index~300x300.gui`, and add the line

`<link rel="import" href="views/nameOfYourFile.gui" />`

## Add Small Icons

For both `index.gui`, and `index~300x300.gui` copy and paste an extra small circle code. It should look something like this for the ionic:

```
    <circle id="small-clothing" cx="245" cy="240" r="6" fill="#61C3FF" opacity="0.2" />
    <image id="image" x="240" y="235" width="10" height="10" href="images/icons/light_clothes.png" load="sync" />
```

Make sure that you shift the `cx` value of `<circle>` up by 20, and the `x` value of the `<image>` by 20

## Link to code


