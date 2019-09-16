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

Make sure that you shift the `cx` value of `<circle>` up by 20, and the `x` value of the `<image>` by 20

## 5. Link to code `app>index.js`
### 5.1 Add function to flow
Find the line `const allFlows = [showThermal, showLight, showNoise, showIndoor, showInOffice, showMood ]`, should be around line145.

Add show*nameOfYourFlow* to this array

### 5.2 Add small Icons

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

## 5.3. Import new GUI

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

Afterwards append this to the subsequent line
```js
//Useed to set all views to none when switching between screens
const allViews = [clockface, indoorOutdoor, inOffice, warmCold, brightDim, loudQuiet, happySad, clothing, thankyou, clockblock]
```

## 5.4 Import Buttons

Below that, import your buttons, it should look like this 

```js
// buttons
const light_comfy = document.getElementById('light_comfy')
const prefer_loud = document.getElementById("prefer_loud");
const prefer_quiet = document.getElementById("prefer_quiet");

```
 The id's are what you set when you used the `<use>` command when creating your .gui file in step 1

## 5.5. Create a function that displays this view.

It should have the same name that you set in step 5.1

And it should look like this
```js
function showMood(){
  allViews.map(v => v.style.display = "none") // set all other view to none
  happySad.style.display = "inline" // display your view
  currentView++ // itterate to what the current view is to move up the flow array
}
```

## 5.6. Add buttons to buttons object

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

## 7.0 Edit Lambda Function `lambda_handler > test.py`
Note: This can only be done by Budslab members that have access to the budslab AWS backend

Add mapping lines, for example

```python
        if 'mood' in bodyData:
            if bodyData['mood'] == 'neutral':
                fields.update({'mood': 10})
            elif bodyData['mood'] == 'sad':
                fields.update({'mood': 9})
            elif bodyData['mood'] == 'happy':
                fields.update({'mood': 11})
```
