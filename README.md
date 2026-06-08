# Custom Marker Holder

A collet-based Markal B Paintstik holder designed to fit on the end of a broomstick.

<p align="center">
  <img width="800" alt="Finished marker holder mounted on a broom handle" src="https://github.com/user-attachments/assets/7fe92053-aa20-4ac2-92a4-182e047835a1" />
</p>

## Background

Coworkers from the Sonic Inspection department came to me looking for a redesign of their existing metal-assembly marker holder tool.

I initially set out with the goal of converting this existing assembly into one that used off-the-shelf, inexpensive parts with minimal machining required. While I did come up with a viable option, it still seemed bulkier and a tad too costly for such a simple tool. I had recently picked up a 3D printer at home and wondered if I could use that as an alternative instead.

The largest motivating factor was that I knew a printed part would be lighter and very cost-effective, even for something custom like this. I started with a standard pipe-thread model from McMaster-Carr as a base — I've modeled threads before, but used a standard one here to save time. What I really cared about, and what I was designing myself, was the means of clamping the marker and adjusting its position properly.

## Knowns

- **Environment:** Will be used in water.
- **Marker diameter:** 17.5 mm without the cardboard sleeve, so I wanted the clamping range to be **17–18 mm**.
- **Marker length:** About 4.5 inches.
- **Broom attachment:** 3/4 ACME broom-handle thread for easy attachment to brooms and poles.
- **Cap thread:** 3/4 NPT.

## The Process

### Modeling the First Prototype

https://github.com/user-attachments/assets/8d5c209c-f6db-4312-94d2-ba0e2c082f67

<p align="center">
  <img width="700" alt="CAD model of the first prototype" src="https://github.com/user-attachments/assets/77a1dcdd-e9d1-415a-8694-cc212342331d" />
  <br />
  <em>The first prototype in CAD.</em>
</p>

<p align="center">
  <img width="500" alt="First test print of the marker holder" src="https://github.com/user-attachments/assets/2ece5825-4b43-40b3-9663-8b0487e6c8e1" />
  <br />
  <em>How it turned out on a test print.</em>
</p>

I was able to get the entire loop of modeling changes, printing, and testing set up and working relatively quickly. That said, my first attempt had quite a few issues that seem obvious in hindsight:

- The fingers on the collet were too thin and very brittle.
- The stress relief was improperly done.
- The tapered part of the cap that forces the fingers inward was too steep, which pinched the marker.

<p align="center">
  <img width="420" alt="First attempt showing thin, brittle collet fingers" src="https://github.com/user-attachments/assets/87a4c012-7ef5-4a5a-8ed5-a2a836c257bb" />
  <br />
  <em>The first attempt — thin fingers and a too-steep taper.</em>
</p>

### Refining the Design

To solve these issues, I:

- Beefed up the fingers.
- Properly designed the slits for stress relief.
- Added an opposite taper on the inner part of the fingers.
- Extended the clamping range to avoid pinching.

For the adjustment mechanism, I went with a thumb screw/knob using a heat-set M5 insert on the plunger. I also learned to properly sketch my profile in 3D and then project it onto the surface, in order to get a proper cut that follows the rotation of the cylinder.

<p align="center">
  <img width="420" alt="Refined design with beefier fingers and thumb-screw adjustment" src="https://github.com/user-attachments/assets/8ff88b46-fbf1-4aca-837d-2fcfca85ee8e" />
  <br />
  <em>The refined design with the thumb-screw adjustment mechanism.</em>
</p>

These changes didn't come without their own problems to solve:

- I had overbuilt it in places that didn't need it, so I removed bulk where possible.
- I had a few failed prints due to improper temperature profiles when using ABS.
- I learned to use dynamic layer heights on the model to speed up print times — I wanted fine detail on the threads, but didn't need it for the bulk of the part.

It took about 5 iterations over the span of roughly a week to really nail down what I was going for. You can see the iteration process below, from left to right, with the final result in front.

## Final Result

<p align="center">
  <img width="800" alt="All iterations of the marker holder with the final version in front" src="https://github.com/user-attachments/assets/f1bb07d8-66a9-4892-96c8-9b57129ef1ba" />
  <br />
  <em>The iteration process, left to right, with the final result in front.</em>
</p>

## Going Forward

There's still room for improvement here, and I'll likely work on these changes:

- Standardize the measurements on the part and create a generator that adds attachment support for various threads other than broomsticks.
- Reduce wasted space and shrink the design's overall length significantly.
