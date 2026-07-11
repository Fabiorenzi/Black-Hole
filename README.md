# Relativistic Black Hole — iPhone WebGL Simulation

A mobile-first, real-time black hole visualization that runs in Safari using WebGL 2.

## Run locally

Because the project uses a service worker, serve it over HTTP instead of opening the file directly.

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Test on iPhone

1. Deploy the folder with GitHub Pages, Netlify, or Vercel.
2. Open the HTTPS address in Safari.
3. Rotate the phone to landscape.
4. Drag with one finger to orbit.
5. Pinch to zoom.
6. Double-tap to reset.
7. Open Settings and select Performance if the device becomes warm.

## Publish with GitHub Pages

1. Create a new public GitHub repository.
2. Add `index.html`, `manifest.webmanifest`, and `service-worker.js`.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/root`.
6. Save and open the published address after deployment completes.

The application has no build step and no runtime backend.

## Add to the iPhone Home Screen

Open the published page in Safari, tap **Share**, then **Add to Home Screen**.

## Scientific model

This is a visual, real-time approximation designed for mobile hardware.

Approximated:
- gravitational bending by iterative ray deflection;
- frame dragging around a rotating black hole;
- accretion-disk lensing;
- Doppler beaming and colour shift;
- photon-ring glow;
- gravitational dimming/redshift.

Artistic:
- procedural plasma turbulence;
- jet appearance;
- background galactic haze;
- bloom-like tone mapping.

Not solved exactly:
- null geodesics in the Kerr metric;
- radiative transfer through plasma;
- magnetohydrodynamics;
- time-delay integration;
- physically calibrated luminosity and spectra.

## Performance troubleshooting

- Use **Performance** quality for older iPhones.
- Close other GPU-heavy browser tabs.
- Disable jets.
- Reduce disk brightness and turbulence.
- Avoid long sessions at Ultra quality.
- Safari may lower frame rate when Low Power Mode is enabled.

## iPhone Safari checklist

- Black hole appears immediately.
- Disk is animated.
- Far side of the disk is visibly bent around the black center.
- Stars distort near the black hole.
- One side of the disk is brighter.
- Drag, pinch, and double-tap work.
- Settings are reachable with one thumb.
- Safe areas avoid the notch and Dynamic Island.
- Page works in portrait and landscape.
- No console shader errors.
- App remains usable when installed to the Home Screen.
