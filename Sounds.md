# Sounds

Path: `/sounds`

Browse and play audio files from Amidala's native player (**V2 only**) or an HCR vocalizer. Backend is chosen on [Audio](Audio-Settings).

## Native SD Player Mode *(V2 Only — PCM5102A DAC)*

- **Format:** **MP3** or **WAV**, mono or stereo, **`8–96 kHz`**.
- **Folder layout:** `/sounds` on the microSD card, subfolders **1 level deep** (max `1024` sounds, `128` folders). Referencing a folder name plays a random sound inside it.
- **Playback:** Tap any tile to play (stops previous sound). Header controls: **Select**, **Stop**, **Rescan**.
- **Upload:** Open a folder and click **Upload here** (multiple `.mp3`/`.wav`, prompts before replacing same-name files; blocked while moving).
- **Organize:** **+ New folder**, **Delete folder** *(empty folders only)*, and drag-and-drop or **Select → Move to** chips to move sounds between folders.
- **Volume:** Adjusted on [Droid Control](Droid-Control), [Audio](Audio-Settings), controller wheel, or `AM,AUDIO,VOL`.

## HCR Mode *(V2 & V2 Lite — HCR Firmware v7+)*

- Lists WAV files on the HCR's SD card (requires HCR TX wired to Amidala).
- Pick **Channel A** or **Channel B**, click **Refresh**, and use **Play** / **Stop** on any row.
- Upload/move/delete are not available for HCR — manage files on the HCR's SD card directly.
