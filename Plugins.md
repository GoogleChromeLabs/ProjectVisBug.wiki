Writing a plugin is exporting an array of matching commands to invoke your exported function. 

<br>

#### Template/Starter:
```js
export const commands = []
export default async function(selected) {
  // selected is optional and represents the elements currently selected with VisBug
}
```

<br>

#### Example:
> [Barrel Roll](https://github.com/GoogleChromeLabs/ProjectVisBug/blob/master/app/plugins/barrel-roll.js)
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

#### Register your plugins commands and function
1. [import your commands and function](https://github.com/GoogleChromeLabs/ProjectVisBug/blob/master/app/plugins/_registry.js#L2) 
```js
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