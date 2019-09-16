## Create new .gui file

in `resources>views`, create a new .gui file (you can just duplicate an existing one and use it as a template)

Change the `<svg id = "choose your custom id"` in the top line. You will use this to identify the question you are asking

I have already created templates for the buttons which can be found in `resources>components`. This can be used to support the design of your screen

You can simply import one of these templates using the `<use>` command. Afterwards use `<set>` to change the colour, icons, text etc.


## Design the icons

Create your custom icons using an editor of your choice. The icons must be saved as png's for now. We still haven't got SVG's working correctly for some odd reason.

The icons are imported using `<set href="image" attributeName="href" to="images/icons/prefer_dimmer.png"/>` for example


## Link to 




