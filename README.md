# EMBER-06 | Autonomous Fire Response

## Run the simulation

Extract the entire ZIP, open index.html in Chrome or Edge with WebGL enabled, and select **Activate robot**. The simulation runs offline. No server or package installation is needed. Traffic starts moving as soon as the city loads.

## What to watch

The robot travels to a fire, aims its water cannon and sprays until the fire goes out. It returns to a hydrant when its reserve falls below 3,000 liters at a dispatch decision. The tank holds 6,000 liters. New incidents appear automatically, so the simulation continues until you pause or reset it.

The radar uses orange for fires, cyan for hydrants, gray for traffic and white for the robot. The thermal scan panel counts active and extinguished fires.

## Controls

| Control | Action |
| --- | --- |
| Activate robot | Start autonomous dispatch and enable audio |
| Pause / Resume | Stop or continue the simulation |
| Sound on / Sound off | Toggle vehicle, siren and water sounds |
| City tour | Cycle through traffic, intersection and aerial shots |
| City view | See the street grid from above |
| Drag | Orbit the robot or pan in City view |
| Mouse wheel or pinch | Adjust zoom |
| Follow robot or double-click | Restore the automatic chase camera |
| Reset | Restart the scene and clear the counters |

If startup fails, check that WebGL is available and reload the page.

## Files and credits

- index.html contains the simulation source, shaders, synthesized audio, Three.js and the embedded robot model.
- assets/Ember06-Steel.glb is the same model exported separately for 3D editors. It has six wheel nodes, a rotating cannon base, an elevation pivot and a water outlet.
- assets/Ember06-Steel.jpg shows the vehicle from three angles.
- THREE-LICENSE.txt contains the Three.js MIT license.

The vehicle was rebuilt in Blender using a Meshy-generated visual reference. The GLB is the Blender reconstruction. Visual reference created with Meshy (https://www.meshy.ai/) under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

This is an interactive demonstration. The fire behavior, vehicle sensors, routing and water consumption are simulated.
