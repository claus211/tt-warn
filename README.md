# TT-Warn

AI-powered camera and radar collision warning system for time-trial cyclists.

TT-Warn explores whether forward-facing camera and radar sensors can provide timely warnings of obstacles in a cyclist’s path, particularly when riding in an aerodynamic position with limited forward visibility.

The initial focus is on large obstacles such as parked vehicles, with pedestrians as a further detection target.

## Project status

Early development — hardware selection and data collection planning.

The first milestone is a bike-mounted sensor recorder. Models and collision-warning algorithms will be developed and evaluated offline before live warnings are introduced.

This is an experimental project, not a validated safety device. Riders must maintain awareness of the road and must not rely on the prototype to prevent collisions.

## Initial scope

- Riding speeds up to 50 km/h.
- Forward detection of vehicles and other large obstacles.
- Investigation of pedestrian detection.
- Outdoor recording under representative riding conditions.
- Camera and radar fusion for estimating collision risk.
- Offline replay, training and evaluation.

Small debris, potholes and narrow obstacles are outside the initial scope.

A key challenge is distinguishing an obstacle in the rider’s projected path from an object safely beside it. Detecting a nearby parked car should not automatically trigger a warning.

## Development approach

### 1. Collect data

Build a recording platform that captures:

- Forward-facing video.
- Radar detections, including available range, velocity and angle information.
- IMU measurements.
- Wheel speed.
- Manually marked events.
- Sensor settings, calibration and timestamps.

The recorder does not need to run AI inference. Its priorities are reliable acquisition, usable timing information and recording quality.

### 2. Develop and evaluate offline

Use recorded rides and controlled scenarios to:

- Annotate obstacles and relevant events.
- Train or adapt visual detection models.
- Associate camera observations with radar detections.
- Estimate object tracks, the rider’s path and time to collision.
- Evaluate missed detections, false warnings and warning lead time.

### 3. Test live warnings

Deploy candidate algorithms on suitable development hardware and evaluate end-to-end latency and warning behaviour in controlled tests.

### 4. Select deployment hardware

Choose the final embedded platform after measuring model accuracy, compute requirements, power consumption and latency.

The recording hardware is a development tool and does not define the final product architecture.

## Proposed recording hardware

| Component | Initial choice | Purpose |
|---|---|---|
| Computer | Raspberry Pi 5, 4GB | Sensor acquisition and logging |
| Storage | 1TB NVMe SSD with compatible adapter | Video and sensor recordings |
| Camera | Luxonis OAK-1, fixed-focus IMX378 USB version | Forward video with onboard encoding |
| Radar | Texas Instruments AWR1843BOOST | Range and relative-motion measurements |
| IMU | ICM-20948 breakout | Bike motion measurements |
| Speed sensor | Wired wheel sensor | Bike speed |
| Event input | Button and USB microcontroller | Mark events during recording |
| Power | External battery with regulated supplies | Mobile operation |

Hardware choices remain provisional.

The initial radar recording path captures the evaluation board’s processed output. Raw radar ADC capture would require additional hardware.

## Recording and synchronization

The initial video target is 4K at 30 fps, subject to recording and image-quality tests.

Recordings should preserve:

- Sensor timestamps and host receipt times.
- Frame and packet sequence information.
- Exposure settings and relevant sensor configuration.
- Calibration identifiers.
- Dropped-frame, communication and power-related errors.

Connecting sensors to the same computer does not automatically synchronize them. Clock offsets, drift and transport delays must be measured and accounted for.

Camera, radar and IMU mounting must remain rigid enough to preserve calibration.

## Evaluation priorities

- Detection range and warning lead time.
- Missed obstacles and false warnings.
- Objects in the riding path versus roadside objects.
- Performance on bends and during steering.
- Vibration, motion blur and rolling-shutter effects.
- Changes in lighting and weather.
- Recording reliability and, later, live processing latency.

Success means producing useful, timely warnings with an acceptable false-warning rate—not simply detecting objects in individual frames.
