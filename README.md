# NVIDIA Motion Clarity Profile v0.3

Experimental NVIDIA Profile Inspector configuration focused on motion clarity, consistent frame delivery, responsiveness and low perceived input latency in competitive gaming.

## Observed results

The gaming experience on my system is unlike anything I've experienced in 24 years of gaming.

Even at approximately 200 FPS on a 280 Hz OLED monitor, the perceived motion clarity and fluidity feel comparable to a much higher refresh rate display.

- Exceptional motion clarity during rapid camera movements.
- Extremely responsive mouse input.
- Unusually consistent perceived frame pacing.
- Improved visual tracking of moving targets.
- Approximately 7 ms reported latency without Frame Generation and 8 ms with Frame Generation in MW4.
- Significant perceived improvements in both CS2 and Modern Warfare 4.

## Tested hardware and software

| Component | Configuration |
|---|---|
| CPU | AMD Ryzen 7 9800X3D |
| GPU | NVIDIA RTX 4070 Ti |
| Monitor | 280 Hz OLED Asus XG27AQWMG Variable Refresh Rate Enabled | 
| NVIDIA driver | 621.40 |
| NVIDIA Profile Inspector | 3.0.2.3 |
| Win32PrioritySeparation | 38 decimal / 0x26 hexadecimal |
| Windows power plan | High Performance — completely default settings |

## Experimental driver settings

The profile includes hidden and undocumented NVIDIA driver settings related to:

- Hardware Collapse Flip
- SILK Smoothness Ultra
- G-SYNC and ULMB behavior
- VSync behavior flags
- InterChannelSync
- Buffer-flipping behavior
- OS Variable Refresh Rate Override
- Driver synchronization and frame presentation
- Additional internal driver parameters

The exact mechanism responsible for the observed improvements is currently under investigation.

## Installation

1. Download the `.nip` profile from this repository.
2. Open NVIDIA Profile Inspector.
3. Export and back up your existing NVIDIA profiles.
4. Restore the individual CS2 and MW4 profiles to their NVIDIA defaults.
5. Import the experimental profile.
6. Apply changes.
7. Restart your computer.
8. Test your games.

The experimental profile is intended to be applied globally.

## Community testing

I'm particularly interested in feedback from users with high-refresh-rate OLED monitors and different NVIDIA GPU architectures.

Please include the following information when reporting your results:

- GPU and CPU
- Monitor model and refresh rate
- NVIDIA driver version
- Game and average FPS
- G-SYNC and VSync configuration
- Frame Generation and Reflex status
- Perceived motion clarity
- Mouse responsiveness
- Frametime and latency measurements, if available

PresentMon, FrameView, NVIDIA LDAT and high-speed camera measurements are especially welcome.

## Disclaimer

This is an experimental driver configuration, not a conventional FPS optimization profile.

The reported improvements are currently based on personal observations and software-reported latency measurements. I am not claiming to have unlocked a hidden 600 Hz mode or confirmed that G-SYNC or ULMB is physically active.

Some settings may be inactive, hardware-dependent or incompatible with certain driver versions.

Back up your original profiles before testing. Results may vary.

## Project status

**Current version:** v0.3

**Status:** Experimental — community testing and reverse engineering.

The goal is to identify, isolate and understand the exact driver settings responsible for the observed improvements in motion clarity, frame delivery and responsiveness.
