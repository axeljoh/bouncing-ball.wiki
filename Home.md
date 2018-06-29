# Welcome to the bouncing-ball wiki!
This is a demo application using AngularJS and bootstrap.

## Requirements

### UI

Application has three panels
* Start demo panel
* Settings panel
* Bouncing ball panel

### Settings panel
* Speed setting scale from 1-10. Physical speed "unit" freely selectable
* Start angle setting from -90 degrees to +90 degrees
* Ball color options: blue, green and magenta. Use dropdown control.

### Bouncing ball panel
Ball starts with set speed from the middle of the left side of the panel, 0 angle being directly to the right. Negative angle towards up and positive angle towards down. Bouncing angle is equal to coming angle. Start happens always from the same place and ball bounces from the walls 5 times and then stops.

## Implementation

### Components
* [[Ball component]]