# CyberHub Desktop

Find the prompt behind an image, compare two generations, and save the settings worth using again. CyberHub Desktop reads images where you keep them, including external drives and mounted network shares. Browsing and editing local files work offline, without an account.

[Download the latest release](https://github.com/cyberdeliaAI/CyberHub-Desktop-releases/releases/latest) · [See the tools in action](https://www.cyberdesktop.app/#tools) · [Release history](https://github.com/cyberdeliaAI/CyberHub-Desktop-releases/releases)

## Download CyberHub Desktop 0.3.0

| Platform | Download | Requirements |
| --- | --- | --- |
| Windows | [Windows x64 ZIP](https://github.com/cyberdeliaAI/CyberHub-Desktop-releases/releases/download/v0.3.0/CyberHub-Desktop-0.3.0-Windows-x64.zip) | Windows 10 or 11 with Microsoft Edge WebView2 Runtime |
| macOS | [Universal Mac ZIP](https://github.com/cyberdeliaAI/CyberHub-Desktop-releases/releases/download/v0.3.0/CyberHub-Desktop-0.3.0-macOS-universal.zip) | Apple Silicon or Intel |
| Linux | [Linux x86-64 tar.gz](https://github.com/cyberdeliaAI/CyberHub-Desktop-releases/releases/download/v0.3.0/CyberHub-Desktop-0.3.0-Linux-x64.tar.gz) | Ubuntu 22.04 build with GTK 3 and WebKitGTK 4.1 |

Choose the archive for your computer. GitHub's automatic “Source code” archives contain the files from this download page. The application is in the platform archives above.

[Release notes](https://github.com/cyberdeliaAI/CyberHub-Desktop-releases/releases/tag/v0.3.0) · [SHA-256 checksums](https://github.com/cyberdeliaAI/CyberHub-Desktop-releases/releases/download/v0.3.0/SHA256SUMS.txt)

## Install and try the demo

Quit any running copy before updating. Try the demo to explore twelve simple colour test images in a temporary catalog. Quit the demo and open Desktop normally when you are ready to add your folders.

### Windows

Extract the entire ZIP into a folder you can write to, such as a folder under Documents. Keep the extracted files together. Open **CyberHub Desktop.exe** to start, or **Start demo.cmd** to explore the sample catalog.

### macOS

Extract the ZIP, drag **CyberHub Desktop.app** to **Applications**, then open it from there. The app is signed with an Apple Developer ID and notarized by Apple.

To try the demo from Terminal, run

```sh
open -n "/Applications/CyberHub Desktop.app" --args --demo
```

### Linux

Extract the archive, open a terminal in the extracted folder and run `./cyberhub-local-gallery`. Add `--demo` for the sample catalog. The Ubuntu runtime libraries include `libwebkit2gtk-4.1-0`, `libgtk-3-0`, `libxdo3`, `libdbus-1-3`, `libkeyutils1` and `librsvg2-2`.

On Linux, use JSON for Prompt Library imports. API keys are kept by GNOME Keyring or KWallet; without one of these, you may need to enter them again after rebooting. Install new releases manually.

## Your first five minutes

1. **Find a folder.** In **Gallery**, choose **Add folders…**. Desktop indexes PNG, JPEG, WebP, BMP and TIFF files in place. Each computer keeps its own thumbnails and catalog.
2. **Find a render.** Press **Ctrl+K** or **⌘K** and type a few words from a filename or prompt. Open an image to inspect its model, seed and generation settings. Press **F** to mark a favorite.
3. **Compare results.** Select two to four images, even across Gallery pages, and choose **Compare**. Look for differences in the prompt, sampler or seed.
4. **Reuse a prompt.** Choose **Save to Library** to keep an image's prompt as a card. You can organize cards with folders and tags.
5. **Choose where to start.** Open **Home** for a tour of the tools. Set **Settings → Appearance → Start page** to open your preferred tool next time.

![Gallery showing a collection of AI-generated images with model badges and generation details](https://www.cyberdesktop.app/images/gallery-overview.webp)

## Beyond the gallery

| Goal | Where to go |
| --- | --- |
| Inspect an image without adding its folder | **Viewer** reads metadata and can edit PNG text. |
| Restore metadata after upscaling | **Meta Copy** transfers the original PNG's metadata to a new copy of the upscale. |
| Prepare a set of images | **Cropper** resizes and crops. **Overlay** adds text from image metadata. |
| Build a training set | **LoRA Dataset** prepares images and captions. **LoRA Info** inspects model files. |
| Write or revise prompts | **Scene Director** can generate scenes, describe several images with a vision model or rewrite a text file of prompts. Use **Save all…** to export batch results before you start another run or quit. |
| Find model files | **Models** searches Civitai and Hugging Face and downloads files to folders you choose. |

Open **Help** in the app for the full manual and keyboard shortcuts.

## Privacy and updates

Desktop keeps favorites, tags and collections in its local catalog. Civitai, Hugging Face, language model servers and ComfyUI are optional. If you connect a remote model server, prompts and any images used by that workflow go to the server you select in **Settings → AI**.

Desktop checks GitHub for stable releases once a day by default. Change this in **Settings → Updates**, or choose **Check for updates** on **Home**. Windows and macOS can install verified updates when the app is in a writable location.

<details>
<summary>Verify a download</summary>

Compare the full hash with the line for your archive in [SHA256SUMS.txt](https://github.com/cyberdeliaAI/CyberHub-Desktop-releases/releases/download/v0.3.0/SHA256SUMS.txt). Run the command from the folder containing your download.

**Windows PowerShell**

```powershell
Get-FileHash .\CyberHub-Desktop-0.3.0-Windows-x64.zip -Algorithm SHA256
```

**macOS**

```sh
shasum -a 256 CyberHub-Desktop-0.3.0-macOS-universal.zip
```

**Linux**

```sh
sha256sum CyberHub-Desktop-0.3.0-Linux-x64.tar.gz
```

If the hashes differ, discard the archive and download it again from the official release page.

</details>

## Help

Ask your question on [GitHub](https://github.com/cyberdeliaAI/CyberHub-Desktop-releases/issues). Everyone can read it. For something private, email info@cyberdelia.nl.

## License

CyberHub Desktop is free for personal and business use. It is closed-source software. The images you make are yours. Read the [license](LICENSE.md). It replaces the license agreement in the archives of 0.3.0 and earlier. Each archive also includes the third-party notices. Please share the [official download page](https://github.com/cyberdeliaAI/CyberHub-Desktop-releases/releases/latest) with others.
