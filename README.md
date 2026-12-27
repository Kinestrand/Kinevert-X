# Kinevert-X

Kinevert-X opens, inspects, repairs and converts 3D assets on Windows x64. Work locally with meshes, CAD parts, garments and Gaussian splats.

[**Download Kinevert-X for Windows x64**](https://github.com/Kinestrand/Kinevert-X/releases/download/v1.1.2/Kinevert-X-1.1.2-win32-x64.zip)  |  [Release notes and checksums](https://github.com/Kinestrand/Kinevert-X/releases)

## Start the portable app

1. Under **Assets**, choose the ZIP whose name ends in **win32-x64.zip**. GitHub’s automatically generated source archives contain this documentation only.
2. Extract the entire ZIP to a short, writable path such as **C:\Apps**. Keep the extracted files together.
3. Open **Kinevert-X.exe**. Drop a model into the window and press **F** to frame it.

The Windows preview is unsigned. To check a download, run `Get-FileHash .\Kinevert-X-1.1.2-win32-x64.zip` in PowerShell and compare the result with the SHA-256 file on the release page.

## What to expect

- Try OBJ, GLB, glTF, FBX, STEP, IGES, PLY, SPZ, SPLAT or SOG input. Output choices depend on the asset type. STL cannot store UVs or material assignments.
- Mesh conversion and automatic retopology are separate operations. Compare outlines, openings and seams before using a generated cage. Automatic retopology can distort details or produce intersections. Complex assemblies may fail quality checks and block export.
- CAD previews are tessellated. An exported mesh does not preserve a parametric feature tree or certify manufacturing tolerances.
- Model processing runs locally. **About** offers an optional GitHub update check. Third-party notices are included in the extracted folder.

[Report a problem](https://github.com/Kinestrand/Kinevert-X/issues) with the app version, Windows version, input format, settings and steps to reproduce it. Issues are public. Leave private models and personal paths out of reports.
