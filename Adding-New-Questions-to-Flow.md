1. Flow can be changed by creating a flow.json in  `resources/flows/`. Use `main-flow.json` as a template
2. The new flow must be imported in `app/index.js`, and `settings/index.jsx`
3. `settings/index.jsx` will also need to be modified to get new icons
4. Note that if you don't want the user to modify the flow, you can prevent this by deleting `<Section>` that allows users to select a flow


***
## Depreciated version for old cozie versions

Difficulty Level: Medium

Time Required: 1-2 hours

Note: The clockface and app can be modified by anyone. However if you are also using the budslab backend, please contact a member of the budslab team so that they can update the backend as well. Back-end updates only take 10min, so it's no problem :)

## 1. Create new .gui file

in `resources>views`, create a new .gui file (you can just duplicate an existing one and use it as a template)

Change the `<svg id = "choose your custom id"` in the top line. You will use this to identify the question you are asking

I have already created templates for the buttons which can be found in `resources>components`. This can be used to support the design of your screen

You can simply import one of these templates using the `<use>` command. Be sure to change the id's of the button, you will need this later . Afterwards use `<set>` to change the colour, icons, text etc.


## 2. Design the icons

Create your custom icons using an editor of your choice. The icons must be saved as png's for now. We still haven't got SVG's working correctly for some odd reason.

The icons are imported using `<set href="image" attributeName="href" to="images/icons/prefer_dimmer.png"/>` for example


## 3. Link to `index.gui`

open both `index.gui`, and `index~300x300.gui`, and add the line

`<link rel="import" href="views/nameOfYourFile.gui" />`

## 4. Add Small Icons

For both `index.gui`, and `index~300x300.gui` copy and paste an extra small circle code. It should look something like this for the ionic:

```
    <circle id="small-clothing" cx="245" cy="240" r="6" fill="#61C3FF" opacity="0.2" />
    <image id="image" x="240" y="235" width="10" height="10" href="images/icons/light_clothes.png" load="sync" />
```

Make sure that you change the: 
* `id` of the `<circle>`
* shift the `cx` value of `<circle>` up by 20, and the `x` value of the `<image>` by 20

## 5. Link to code `app>index.js`
### 5.1 Add small Icons

Find the line 
```
const smallIcons = [document.getElementById("small-thermal"), 
                    document.getElementById("small-light"), 
                    document.getElementById("small-noise"),
                    document.getElementById("small-indoor"),
                    document.getElementById("small-office"),
                    document.getElementById("small-mood")]
```

Add the id of the `<circle>` that you created in the Small Icon Step, in step 4

### 5.2. Import new GUI

Find the lines
```js
//Flow GUIs
const clockface = document.getElementById("clockface");
const indoorOutdoor = document.getElementById("indoor-outdoor");
const inOffice = document.getElementById("inoffice");
const warmCold = document.getElementById("warm-cold");
const brightDim = document.getElementById("bright-dim");
const loudQuiet = document.getElementById("loud-quiet");
const happySad = document.getElementById("happy-sad");
//Clock manipulation guis
const thankyou = document.getElementById("thankyou");
const clockblock = document.getElementById("clockblock");
```
Add a line to import your svg based on the id you set when creating your .gui file, step 1

Afterwards append this to the subsequent line before `clockface, thankyou, clockblock, svg_stop_survey`
```js
//Useed to set all views to none when switching between screens
const allViews = [warmCold, brightDim, loudQuiet, indoorOutdoor, inOffice, 
                            happySad, clothing, svg_air_vel, svg_met, svg_change,
                            clockface, thankyou, clockblock, svg_stop_survey];
```

### 5.3 Import Buttons

Below that, import your buttons, it should look like this 

```js
// buttons
const light_comfy = document.getElementById('light_comfy')
const prefer_loud = document.getElementById("prefer_loud");
const prefer_quiet = document.getElementById("prefer_quiet");

```
 The id's are what you set when you used the `<use>` command when creating your .gui file in step 1

### 5.4. Add buttons to buttons object

Find lines

```js
let buttons = [{
    value: 'comfy',
    obj: comfy,
    attribute: 'comfort',
  }, {
    value: 'notComfy',
    obj: notComfy,
    attribute: 'comfort',
  }, {
```

and add the new buttons to this Object

## 6. Allow for selection in Settings

Open `settings>index.js` and find lines
```
<Section>
        <Select
          label={`Select Questions`}
          multiple
          settingsKey="flow_index"
          options={[
            {
              name: "Thermal",
              value: "showThermal",
              subLabel: "Prefer Warmer, Prefer Cooler, Comfy",
              img: thermal
            },
            {
              name: "Light",
              value: "showLight",
              subLabel: "Prefer Brighter, Prefer Dimmer, Comfy",
              img: light
            },
            {
              name: "Noise",
              value: "showNoise",
              subLabel: "Prefer Louder, Prefer Quieter, Comfy",
              img: noise
            },
            {
````

Add a further setting with the value related to the function set earlier.

An import icon
```
import icon_met from '../resources/images/icons/met_exercising.png';
```
