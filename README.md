# Unseen Files Telugu Studio

Turn a voice recording into a 16:9 mystery video in your browser. The editor combines timed shots, camera motion, music and the same channel identity on every export.

## ఫోన్‌లో వాడే విధానం

1. Chromeలో సైట్ తెరిచి కథ ఆడియో ఎంచుకో.
2. ఆడియోలో కథ ఒక్కటే ఉంటే **కథ మాత్రమే** ఎంచుకో. ప్రతిసారీ అదే ఇంట్రో, ఎండింగ్ వాటి ఒరిజినల్ వాయిస్‌తో వస్తాయి.
3. నీ ఆడియోలోనే రెండూ ఉంటే **ఇంట్రో, ఎండింగ్ ఉన్నాయి** ఎంచుకో. ఆడియో అలాగే ఉంటుంది. ఆ మాటలకు సరిపోయేలా ఛానల్ క్లిప్స్ కనిపిస్తాయి.
4. **Auto** మొదట్లో వెల్కమ్, చివర్లో సబ్‌స్క్రైబ్ మాటలను విడివిడిగా గుర్తించడానికి ప్రయత్నిస్తుంది. మాటలు తప్పుగా గుర్తిస్తే పై సెట్టింగ్ మార్చు.
5. ముందు చిన్న టెస్ట్ వీడియో చూడు. ఫుల్ వీడియో తయారయ్యే వరకు ట్యాబ్ తెరిచి ఉంచు. తర్వాత ఫోన్‌లో సేవ్ చేసుకో.

## Channel files

- [Logo](brand/logo.png) is the original watermark used at the upper right of story shots.
- [Opening](brand/intro.mp4) runs for 14.125 seconds. [Closing](brand/outro.mp4) runs for 14.75 seconds. Both are 1920 × 1080 at 24 fps.
- The matching MP3s provide the soundtrack. Four cards from the same masters cover browsers that cannot decode the clips during export. The editor also offers downloads of the original MP4s and logo.
- The short test renders up to 15 seconds of the recording and skips the extra closing clip. Use a full render to check the complete ending.

## Hosting

Import this GitHub repository in Vercel. Select **Other** for the framework, keep the repository root as the project root and leave the build command empty. Serve the root files unchanged over HTTPS. To run locally, use `python3 -m http.server 8000` from this directory and open [localhost](http://localhost:8000).

A public site exposes its static files, including story shots and the reusable welcome and sign-off recordings. Keep the deployment private if these assets are for personal use. The app processes the selected narration and export on the device. Model and code downloads use external hosts. Close the page only after saving your video.

## Rendering and credits

The Full HD canvas is 1920 × 1080 at 24 fps. The browser determines codec and container support. HD mode mixes existing character shots with AI imagery and uses camera moves on stills. Review continuity, faces and timing before publishing. This version does not synthesize moving actors. No paid inference key is required. Downloads, storage, memory, runtime and image quality depend on the device. First use of HD mode requires about 1.2 GB of downloads. The optional FLUX.2 mode is experimental and requires WebGPU and more memory.

The editor uses [Whisper with Transformers.js](https://github.com/huggingface/transformers.js), [ONNX Runtime Web](https://github.com/microsoft/onnxruntime), [SDXS DreamShaper](https://huggingface.co/IDKiro/sdxs-512-dreamshaper), [TAESD](https://github.com/madebyollin/taesd), [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN), [YuNet](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) and [Mediabunny](https://github.com/Vanilagy/mediabunny). See the notices in index.html and the respective model terms. The channel recordings, artwork, story frames and third-party model files have separate rights from the code.
