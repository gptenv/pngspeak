# pngspeak

Encode arbitrary files or data into PNG RGBA pixel values and store the original byte length in an iTXt chunk. The reference tool implements both encoding (`-e`) and decoding (`-d`); decoding reads the RGBA image data and trims it to the recorded length.

Use the original PNG from the reference encoder for recovery. Resizing, recompression, metadata removal, or PNG filters other than the encoder's filter-0 rows can prevent exact recovery. Compare the decoded output with the source using a cryptographic hash before relying on it. The decoder requires `pypng` and the project dependencies in `requirements.txt`.
