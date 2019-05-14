Writing a plugin for VisBug requires 2 things:
1. **An array:** <br>a list of strings that when `/typed` invoke your plugin
1. **A function:** <br>VisBug will invoke your function with selected DOM 

<br>

#### Template/Starter:
```js
export const commands = []

export default async function(selected) {
  // selected is optional 
  // selected is a nodeList containing the elements currently selected with VisBug
}
```

<br>

## Step 1
Have an idea and write a function that does it. Here's the [Barrel Roll](https://github.com/GoogleChromeLabs/ProjectVisBug/blob/master/app/plugins/barrel-roll.js) plugin as an example:

```js
// VisBug won't allow registering a command that's already taken
export const commands = [
  'barrel roll',
  'do a barrel roll',
]

export default async function() {
  // full access to the page dom: document.body, window, etc
  document.body.style.transformOrigin = 'center 50vh'
  
  await document.body.animate([
    { transform: 'rotateZ(0)' },
    { transform: 'rotateZ(1turn)' },
  ], { duration: 1500 }).finished

  document.body.style.transformOrigin = ''
}
```

<br>

## Step 2:
#### Register your plugins commands and function
1. [import your work](https://github.com/GoogleChromeLabs/ProjectVisBug/blob/master/app/plugins/_registry.js#L2) 
```js
// plugins/_registry.js
import { commands as barrel_roll_commands, default as BarrelRollPlugin } from './barrel-roll'
```
2. [register](https://github.com/GoogleChromeLabs/ProjectVisBug/blob/master/app/plugins/_registry.js#L19)
```js
...commandsToHash(barrel_roll_commands, BarrelRollPlugin),
```

<br>

#### Finalizing
test, debug, create a PR 💀🤘

<br><br>
[Current plugins](https://github.com/GoogleChromeLabs/ProjectVisBug/tree/master/app/plugins)