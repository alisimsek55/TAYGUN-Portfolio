# TAYGUN

**A fixed-wing UAV. Our capstone and TEKNOFEST team project.** · [Türkçe](README.md)

<!-- film -->
<a href="https://cdn.jsdelivr.net/gh/alisimsek55/TAYGUN-Portfolio@main/media/taygun-film-1080p.mp4"><img src="media/poster.jpg" width="100%" alt="Watch the TAYGUN film in 1080p"></a>
<!-- /film -->

<sub>79 seconds, 1080p, with sound. A Blender render of the CAD model, not flight footage. 501 parts, one aircraft.</sub>

## What I do on the team

I work on flight simulation and software integration.

- **Found and reported a PX4 bug:** in v1.18.0, a fixed-wing aircraft switched from Mission to Offboard followed the wrong path. I showed the cause with three SITL logs ([report](https://github.com/PX4/PX4-Autopilot/issues/30130)), and the fix was [merged into PX4](https://github.com/PX4/PX4-Autopilot/pull/30271).
- **800+ Python tests** run in GitHub Actions on every push to the flight software.
- **PX4, Gazebo and QGroundControl** integration, with takeoff, return-to-launch and landing at a set point tested in simulation.
- **Computer vision:** target detection and tracking experiments on the simulated camera feed with Python and OpenCV.

<table>
  <tr>
    <td width="33%"><img src="media/flight-controller.webp" alt="Cube Orange+"></td>
    <td width="33%"><img src="media/airframe.webp" alt="Fuselage frames"></td>
    <td width="33%"><img src="media/motor.webp" alt="Brushless motor"></td>
  </tr>
</table>

TAYGUN is a team project; aircraft design and the custom detection model are separate workstreams. The results here come from simulation.

## The example in this repo

The flight code is in a private team repo. `telemetry_summary.py` is a standalone example written for this portfolio: it reads a JSON Lines log and reports duration, altitude, ground speed and time in each mode. The sample data is **synthetic**. It needs Python 3.10+ and no packages.

```bash
python telemetry_summary.py examples/synthetic_telemetry.jsonl
python -m unittest discover -s tests -v
```

[Ali Şimşek on GitHub](https://github.com/alisimsek55) · [LinkedIn](https://www.linkedin.com/in/ali-%C5%9Fim%C5%9Fek-701a88294/)
