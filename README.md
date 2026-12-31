# EduGo virtual labs

Hosted copies of 128 PhET HTML5 simulations used by the EduGo Android app.

Files under `sims/v1/` are the unmodified PhET simulation files apart from one added
`Content-Security-Policy` meta tag, which blocks PhET's own analytics, update checks and
QR-service calls so the app makes no third-party network requests while a simulation runs.
Each file's byte count and SHA-256 are recorded in `sims/manifest.json`.

Simulations © PhET Interactive Simulations, University of Colorado Boulder,
licensed under CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/).
They are offered here free of charge, with no advertising and no paid tier, as the licence requires.
PhET does not endorse EduGo.
