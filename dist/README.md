# Tetorica NGP T6W28 Synth 0.1.0

Run `python3 -m http.server 8000` from this directory and open
http://localhost:8000/. Run the tests with Node.js 22 or later
using `node --test synth-ngp/*.test.mjs`.
Edit the files directly, then reload the browser. No install or build step is required.
The root index opens the editable [Synth interface](synth-ngp/index.html).
Edit [the T6W28 renderer](synth-ngp/t6w28.js), the PCM samples in
[synth-ngp/presets/dac/](synth-ngp/presets/dac/), or the
[JavaScript examples](synth-ngp/examples/). Open Pocket Title in Files and
press Run to play along on CH1.
Monaco uses a CDN. The local text editor also supports Run, Apply and Stop.
To share your edit, zip the contents of this directory with index.html at the root.
Keep the included license notices with redistributed copies.

See [the Synth guide](synth-ngp/README.md) for controls and examples.
