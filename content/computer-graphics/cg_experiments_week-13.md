---
date: 2026-12-04
tags:
  - experiments
noteOrder: "603"
draft: "false"
---
# ask: 
> Attached are all of the notes and code from yesterday's class.
> 
> In order to help you better understand Bsplines, I have also just implemented an interactive diagram that lets you see how a Bspline is constructed. You can find that at the end of the notes in index.html.
> 
> For homework I would like you to incorporate multi-segment splines into a 3D scene. In your spline curve, the derivative should match between successive spline segments.
> 
> You can start from a scene that you have already created, or else create a new one.
> 
> Feel free to use my implementation of the functions evalHermite(), evalBezier() and evalBspline(), which you can find in cubic-curves.html.
> 
> You can use any one or even all of the three types of splines if you'd like. You can apply splines to animation (eg: joint rotation or movement of a hand or foot in an IK system), or to creating organic looking shapes. For example, you might try creating a surface of revolution (the kind of shape that is created on a lathe), using a spline curve to vary the radius. along the axis of the shape. You could also try to use splines to create your own text font.
> 
> If you'd like, you can also try to add an interactive 2D window that lets people create, interact with and modify spline shapes and properties.
> 
> Have fun with it and feel free to use your imagination.


simple cubic implementation: 

![[Screen Recording 2026-12-08 at 23.43.17.mp4]]

``` js

function eval_cubic(ax, bx, cx, dx, ay, by, cy, dy, az, bz, cz, dz, t){
  return {
	x: (ax * t ** 3) + (bx * t ** 2) + (cx * t) + dx,
	y: (ay * t ** 3) + (by * t ** 2) + (cy * t) + dy,
	z: (az * t ** 3) + (bz * t ** 2) + (cz * t) + dz,
  }
}

...

const shape = make_sphere(20);

const ax = 0;
const ay = 7.7;
const az = 0;
const dx = -0.6;

const bx = 0;
const by = 11.7;
const bz = 0;
const dy = -0.6;

const cx = 0;
const cy = 5.0;
const cz = 0;
const dz = -0.6;

const scale = 0.02;

let finish = map(Math.sin(time), -1, 1, -2., 1.5);

for (let t = -2.; t<finish; t+=0.01){
	let coords = eval_cubic(ax, bx, cx, dx, ay, by, cy, dy, az, bz, cz, dz, t);
	m.push();
		m.move(t, coords.y * scale, coords.z * scale);
		m.scale(t * 0.2 + (Math.sin(0.5 + 0.5 * time) * 0.25));
		m.draw(shape, Material.red_plastic);
	m.pop();
}
```

mesh implementation: 

``` js
		  const ax = -1.;
          const ay = -1;
          const az = 1.0;

          const bx = map(Math.cos(time), -1, 1, -5, 5);
          const by = 0.0;
          const bz = 0.;

          const cx = map(Math.sin(time * 0.5), -1, 1, -5, 5);
          const cy = -1;
          const cz = -5.;

          const dx = 1.;
          const dy = 1;
          const dz = 0.;

          function point(u, v){
            let edge = eval_bezier(ax, bx, cx, dx, ay, by, cy, dy, az, bz, cz, dz, u);

            return [
              edge.x * v,
              edge.y * v,
              edge.z * v
            ];
          }

          let shape = make_surface(point);

          let tog = false;

          for (let a = 0; a<Math.PI * 2.; a+=Math.PI * 2 / 4){
            m.push();
              m.rotate_z(a);
              m.scale(0.5);
              m.draw(shape, (tog)? Material.red_plastic : Material.blue_plastic);
              //m.draw(shape, Material.red_plastic);
            m.pop();
            tog = !tog;
        }

```

found bezier points for a letterform: 

