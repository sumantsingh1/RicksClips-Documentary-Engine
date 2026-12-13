# Kokoro narration setup (separate local environment)

The current source workspace indicates `kokoro-onnx==0.6.1`, CPU inference with `af_heart` at `speed=1.0`, 2 intra-op threads, and the int8 English model/voice pack named below. These files are intentionally not committed.

## Windows setup

Run after Python 3.12 is installed. This creates a local TTS environment under the configured work folder, outside the Git repository:

```powershell
$tts = Join-Path $env:RICKSCLIPS_WORK '.tts-kokoro'
$python = Join-Path $tts '.venv'
py -3.12 -m venv (Join-Path $python '')
$pyexe = Join-Path $python 'Scripts\python.exe'
& $pyexe -m pip install --upgrade pip
& $pyexe -m pip install -r .\requirements-kokoro.txt
$models = Join-Path $tts 'models'
New-Item -ItemType Directory -Force -Path $models | Out-Null
$base = 'https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.1'
Invoke-WebRequest "$base/kokoro-v1.0.int8.onnx" -OutFile (Join-Path $models 'kokoro-v1.0.int8.onnx')
Invoke-WebRequest "$base/voices-v1.0.bin" -OutFile (Join-Path $models 'voices-v1.0.bin')
Get-FileHash (Join-Path $models 'kokoro-v1.0.int8.onnx') -Algorithm SHA256
Get-FileHash (Join-Path $models 'voices-v1.0.bin') -Algorithm SHA256
& $pyexe -c "from kokoro_onnx import Kokoro; print('kokoro-onnx import OK')"
```

Expected SHA-256 from this source project's local release manifest:

- `kokoro-v1.0.int8.onnx`: `ae315a79b623f244700e4afb9246c46a26066782e049ba174bf3ba433970ee9c`
- `voices-v1.0.bin`: `bca610b8308e8d99f32e6fe4197e7ec01679264efed0cac9140fe9c29f1fbf7d`

If hashes differ, stop and verify the official release before using the files. The model assets and voices are from [the upstream release](https://github.com/thewh1teagle/kokoro-onnx/releases/tag/model-files-v1.1); base model license is listed in the [Kokoro model card](https://huggingface.co/hexgrad/Kokoro-82M). Do not commit either asset. Review separate voice/model asset terms before redistributing.

## Production integration status

The reusable engine does not provide a generic narration command or script. Existing synthesis code was found inside story-specific production folders and was intentionally excluded. That code uses `af_heart`, natural speed, CPU provider and memory-conscious thread settings, but must not be treated as a reusable engine interface without a separate approved change. The present repository therefore documents installation and assets but does not provide turnkey Kokoro synthesis.
