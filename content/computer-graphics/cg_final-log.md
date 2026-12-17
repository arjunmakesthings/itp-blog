---
date: 2026-12-11
tags:
  - experiments
noteOrder: "608"
draft: "false"
---
cleaned up library. 

perfect spline: 

![[Screenshot 2026-12-11 at 17.52.41.webp]]

code: 

``` js

          //stored as anchor, anchor, control1, control2.
          let points = [
            {x: -aspect + 0.25, y: 0., z: 0},
            {x: aspect - 0.25, y: 0., z: 0},
            {x: -0.4, y: 0.75, z: 0},
            {x: 0.4, y: -0.75, z: 0},
        ]

          //console.log(points[1]);

          //make spheres for points:
          for (let i = 0; i< points.length; i++){
            m.push();
              m.move(points[i].x, points[i].y, points[i].z);
              m.scale(0.02);
              m.draw(shp, Material.blue_plastic);
            m.pop();
          }


          //make bezier between two points.
          for (let t = 0; t < 1.01; t += 0.1) {
            const posis = eval_bezier(
              points[0].x, points[2].x, points[3].x, points[1].x,
              points[0].y, points[2].y, points[3].y, points[1].y,
              points[0].z, points[2].z, points[3].z, points[1].z,
              t
            );

            m.push();
              m.move(posis.x, posis.y, posis.z);
              m.scale(0.02);
              m.draw(shp, Material.red_plastic);
            m.pop();
          }
```

implemented a simple bezier algorithm: 

![[Screenshot 2026-12-11 at 20.15.25.webp]]

algorithm: 

``` txt
          /*
          the algorithm is defined as follows:

          for n times:
            pick two random points on the canvas.
            find the mid point between the two.
            draw the control point of the bezier curve, either up or below.
            render it as a line.
          */
```

code: 

``` js
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />

    <!-- prevent favicon fetch: -->
    <link rel="icon" href="data:," />

    <title>sketch</title>
  </head>
  <body bgcolor="black">
    <!--<canvas id="canvas" width="800" height="800"></canvas>-->
    <canvas id="canvas"></canvas>

    <!-- for debug: -->
    <style>
      canvas {
        /*border: 1px solid white;*/
        margin: 0;
        padding: 0;
        width: 98vw;
        height: 98vh;
        overflow: hidden;
      }
    </style>

    <!-- scripts: -->
    <script src="./assets/lib.js"></script>
    <script src="./assets/webgl.js"></script>
    <script src="./assets/shapes.js"></script>
    <script src="./assets/materials.js"></script>
    <script src="./assets/splines.js"></script>

    <!-- webgl: -->
    <script>
      function Scene() {
        //to make a scene now, we simply define a vertex map (where each thing is, and its size):
        this.vertex_size = 8;
        this.vertex_attributes = {
          a_pos: { size: 3, position: 0 },
          a_nor: { size: 3, position: 3 },
          a_uv: { size: 2, position: 6 },
        };

        this.vertex_shader = `#version 300 es
        uniform mat4 u_mf, u_mi;
        in vec3 a_pos, a_nor;
        out vec3 v_pos, v_nor;

        void main(){
          vec4 pos = u_mf * vec4(a_pos, 1.);
          vec4 nor = vec4(a_nor, 0.) * u_mi;
          v_pos = pos.xyz / pos.w;
          v_pos.z *= -1.;
          v_nor = nor.xyz;
          gl_Position = vec4(v_pos, 1.);
        }`;

        this.fragment_shader = `#version 300 es
        precision highp float;

        in  vec3 v_pos, v_nor;
        out vec4 frag_col;

        uniform vec3 u_amb, u_diff;

        uniform vec4 u_spec;

        uniform float u_time;

        void main() {
        vec3 l_dir = normalize(vec3(-1., -1., 1.));
        vec3 n = normalize(v_nor);

        vec3 v = vec3(0., 0., 1.);

        float sim = dot (n, l_dir);
        vec3 ref = 2. * dot(n, l_dir) * n - l_dir;

        vec3 light = u_amb + u_diff * max (0., sim) + u_spec.rgb * pow(max(0., dot(ref, v)), u_spec.w);

        frag_col = vec4(sqrt(light), 1.);
        }`;

        //define variables:
        let start_time = Date.now() / 1000;
        let m = new Matrix();

        //define shapes to be used:
        let shp = make_sphere(20);

        let loop = true;

        this.update = () => {
          while (loop == true){
          //time:
          let t = Date.now() / 1000 - start_time;
          set_uniform("1f", "u_time", t);

          //resize to active canvas:
          canvas.width = canvas.clientWidth;
          canvas.height = canvas.clientHeight;
          gl.viewport(0, 0, canvas.width, canvas.height);

          let aspect = canvas.width / canvas.height;

          //global transforms:
          m.identity();
          m.perspective(10);
          m.scale(1. / aspect, 1, 1);

          /*
          the algorithm is defined as follows:

          for n times:
            pick two random points on the canvas.
            find the mid point between the two.
            draw the control point of the bezier curve, either up or below.
            render it as a line.

            treat the center point as the light-source, and emit light from that.

            do ray tracing from these light sources.
          */

          const num = 20;
          const range = 0.55;

          for (let i = 0; i< num; i++){
            let start = {x: map(Math.random(),0,1,-range, range), y: map(Math.random(),0,1,-range, range), z: map(Math.random(), 0, 1, -range, range)};
            let end = {x: map(Math.random(),0,1,-range, range), y: map(Math.random(),0,1,-range, range), z: map(Math.random(), 0, 1, -range, range)};

            let mid = {x: (start.x + end.x) / 2, y: (start.y + end.y) / 2, z: (start.z + end.z) / 2};

            mid.y+=map(Math.random(), 0,1, -0.75, 0.75);

            for (let t = 0.01; t< 1.01; t+=0.01){
              const posi = draw_bezier(start, end, mid, mid, t);
              const size = map(t, 0.01, 1.01, 0.01, 0.09);

              m.push();
                m.move(posi.x+size, posi.y+size, posi.z+size);
                m.scale(size);
                m.draw(shp, Material.red_plastic);
              m.pop();
            }

            //debug_view(start, end, mid);

          }

          loop = false;

        }
        };

        function debug_view(start, end, mid){
          m.push();
              m.move(start.x, start.y, start.z);
              m.scale(0.02);
              m.draw(shp, Material.red_plastic);
            m.pop();

            m.push();
              m.move(end.x, end.y, end.z);
              m.scale(0.02);
              m.draw(shp, Material.red_plastic);
            m.pop();

            m.push();
              m.move(mid.x, mid.y, mid.z);
              m.scale(0.02);
              m.draw(shp, Material.blue_plastic);
            m.pop();
        }

        //accept points as objects, and use parameters.
        function draw_bezier(start, stop, control1, control2, t){
          let ax = start.x;
          let bx = control1.x;
          let cx = control2.x;
          let dx = stop.x;

          let ay = start.y;
          let by = control1.y;
          let cy = control2.y;
          let dy = stop.y;

          let az = start.z;
          let bz = control1.z;
          let cz = control2.z;
          let dz = stop.z;

          return {
          x:
            ax * ((1 - t) * (1 - t) * (1 - t)) +
            bx * (3 * (1 - t) * (1 - t) * t) +
            cx * (3 * (1 - t) * t * t) +
            dx * (t * t * t),
          y:
            ay * ((1 - t) * (1 - t) * (1 - t)) +
            by * (3 * (1 - t) * (1 - t) * t) +
            cy * (3 * (1 - t) * t * t) +
            dy * (t * t * t),
          z:
            az * ((1 - t) * (1 - t) * (1 - t)) +
            bz * (3 * (1 - t) * (1 - t) * t) +
            cz * (3 * (1 - t) * t * t) +
            dz * (t * t * t),
        };
        }
      }

      gl_start(canvas, new Scene());

      //since i have frag in a different file:
      //let scene = new Scene();
      //fetch('./frag.frag').then(r => r.text()).then(src => {
      //  scene.fragment_shader = src;
      //  gl_start(canvas, scene);
      //});
    </script>
  </body>
</html>


```

some interesting texture: 

![[Screenshot 2026-12-14 at 11.17.00.webp]]

samples: 

![[Screen Recording 2026-12-16 at 13.42.02.mp4]]

interesting trick: 

![[Screenshot 2026-12-16 at 13.52.54.webp]]

``` js
              m.push();
                m.move(posi.x, posi.y, posi.z);
                //m.scale(size);
                //m.scale(0.02);
                //m.scale(0.6);
                //m.scale(map(Math.sin(t + time), -1. , 1., 0.0001, 0.009));
                const sc = 0.02
                m.scale(sc, sc, 1.4);
                //m.scale(t % 0.04);
                //m.scale(Math.sin(t)*0.002);
                m.draw(shp);
              m.pop();

```

texture:

![[Screenshot 2026-12-16 at 14.00.45.webp]]

variation: 

![[Screenshot 2026-12-16 at 17.11.27.webp]]
more experiments: 

![[Screenshot 2026-12-16 at 13.52.31.webp]]

![[Screenshot 2026-12-16 at 14.09.09.webp]]
render as spheres but with 4 segments: 

![[Screen Recording 2026-12-16 at 14.11.44.mp4]]

![[Screenshot 2026-12-16 at 14.10.03.webp]]

nicer lighting: 

![[Screenshot 2026-12-16 at 14.32.28.webp]]

other material: 

![[Screenshot 2026-12-16 at 14.34.59.webp]]

calculation done like so:

``` js

          vec3 p = vec3(v_pos.xy, -v_pos.z); //undo z flip, to match normals.

          for (int i = 0; i < NUM_LIGHTS * 3; i += 3) {
            vec3 l_pos = vec3(u_lights[i], u_lights[i+1], u_lights[i+2]);
            vec3 to_l = l_pos - p;
            float d = length(to_l);
            vec3 l_dir = to_l / d;
            float falloff = 1. / (1. + 0. * d * d);

            float sim = dot(n, l_dir);
            vec3 ref  = 2. * sim * n - l_dir;
            light += (u_amb * u_diff * max(0., sim) + u_spec.rgb * pow(max(0., dot(ref, v)), u_spec.w)) * falloff;
          }

```

shape fill using implicit fill from class: 

![[Screenshot 2026-12-16 at 15.09.28.webp]]

compositionally interesting: 

![[Screenshot 2026-12-16 at 15.22.27.webp]]

texture:

![[Screenshot 2026-12-16 at 15.27.37.webp]]
code: 

``` js
              const bumps = 2;

              m.push();
                m.move(posi.x, posi.y, posi.z);
                //m.scale(size);
                //m.scale(0.02);
                //m.scale(0.6);
                //m.scale(map(Math.sin(t * time), -1. , 1., 0.0001, 0.009));
                let k = 0.5 - 0.5 * Math.cos(t * bumps * 2 * Math.PI);

                //m.scale(map(Math.sin(t), -1. ,1., 0.002, 0.09));
                m.scale(map(k, 0, 1, 0.0009, 0.02));
                //m.scale(t % 0.04);
                //m.scale(Math.sin(t)*0.002);
                m.draw(shp, Material.red_plastic);
              m.pop();
            }
          }

```


