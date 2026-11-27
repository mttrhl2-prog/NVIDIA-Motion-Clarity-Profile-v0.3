# NVIDIA-Motion-Clarity-Profile-v0.3

The NVIDIA profile includes experimental settings related to Collapse Flip, SILK Smoothness Ultra, G-SYNC/ULMB behavior, VSync behavior flags, InterChannelSync and several other internal driver parameters.

The profile is applied globally, and I restored the individual CS2 and MW4 profiles to their NVIDIA defaults before testing.

I'm not claiming that every setting is functional or that I've unlocked a hidden 600 Hz mode. I also haven't confirmed which combination of settings is responsible for the effect, or whether G-SYNC/ULMB is actually active at the hardware level.

I'm sharing my global profile for community testing and reverse engineering.

I'd especially like feedback from people using high-refresh-rate OLED monitors, as well as anyone capable of measuring frame presentation, latency distributions and motion clarity using PresentMon, FrameView, LDAT or high-speed cameras.

Please back up your existing NVIDIA profiles before importing this one. These are experimental and undocumented settings, so results may vary depending on your GPU, driver, monitor and game.

Let me know how it feels on your setup. I'm genuinely curious whether others can reproduce what I'm experiencing and help identify the exact driver settings responsible for it.
