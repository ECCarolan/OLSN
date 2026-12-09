# Firefox, DRM and Amazon Prime Video

Browser codec support and DRM support solve different problems. A browser can have audio and video decoders and still be unable to play a protected streaming title if DRM playback is disabled or its content-decryption module is unavailable.

## What happened in our test

On Firefox 158, Prime Video first displayed a message that DRM playback needed to be enabled. At that point, the profile had no Widevine CDM directory, so Widevine initialization had not been demonstrated. The system also had ordinary media decoding support, including H.264, HEVC, VP9, AV1 and AAC. Those codecs did not resolve the DRM warning.

After the browser's **Play DRM-controlled content** setting was enabled and Widevine 4.10.3112.0 was present, a previously available Prime Video title rendered video frames. No EME or Widevine playback error appeared. A short test did not reproduce a reported Firefox 158 Prime Video regression; playback worked after DRM was available. This is one tested browser and title, not a guarantee for every account, region or future browser release.

Mozilla documents the [Firefox DRM setting](https://support.mozilla.org/en-US/kb/enable-drm). A reported [Firefox Prime Video regression](https://bugzilla.mozilla.org/show_bug.cgi?id=2080876) was associated with Firefox 158 and later and has fixes verified by Mozilla for Firefox 159 and 160; Firefox 158 is marked wontfix. Because our test succeeded on Firefox 158 after the DRM condition changed, we did not run a system upgrade to address that regression.

## A useful troubleshooting order

1. Read the browser's playback error. A message asking for DRM points to a different issue than an unsupported media codec.
2. Check whether **Play DRM-controlled content** is enabled in Firefox settings.
3. Allow Firefox to obtain and initialize its Widevine module, then retry playback and look for an actual rendered picture and sound.
4. If DRM is enabled and the module is present but playback still fails, check the browser version and current vendor reports before changing system packages.

Enabling DRM changes a browser privacy/security preference. Make that choice deliberately. Do not treat codec installation, a loaded page or a playing indicator as proof that protected video rendered.
