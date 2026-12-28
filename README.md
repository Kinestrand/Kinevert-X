# Kinevert-X

The idea for this came after my overly ambitious students decided to retopologize CAD models for my advanced motion graphics class rather than just clean them up.  I decided to build a tool to help the next time I teach the class.  I teach in the animation program at MTSU ( https://mtsu.edu/animation ) the #1 program in the state of TN, right outside of Nashville.

Kinevert-X opens, inspects, repairs and converts 3D assets on Windows x64. Work locally with meshes, CAD parts, garments and Gaussian splats.

[**Download Kinevert-X 1.1.3 for Windows x64**](https://github.com/Kinestrand/Kinevert-X/releases/download/v1.1.3/Kinevert-X-1.1.3-win32-x64.zip)  |  [Release notes and checksums](https://github.com/Kinestrand/Kinevert-X/releases/tag/v1.1.3)

## Start the portable app

1. Download the portable ZIP above. GitHub’s source archives contain only the documentation.
2. Extract the entire ZIP to a short, writable path such as **C:\Apps**. Keep the extracted files together.
3. Open **Kinevert-X.exe**. Drop a model into the window and press **F** to frame it.

The Windows release is unsigned. To check a download, run `Get-FileHash .\Kinevert-X-1.1.3-win32-x64.zip` in PowerShell and compare the result with the SHA-256 file on the release page.

## What's new in 1.1.3

- Improved CAD surface fitting around mounting holes and support arms.
- Improved circular guides on multipart meshes and through-strokes at silhouettes.
- Reviewed GLB exports can retain a single material and its embedded textures. The companion OBJ contains the quad mesh.
- Improved recovery when an export fails or an asset cannot be cleared.

## What to expect

- Try OBJ, GLB, glTF, FBX, STEP, IGES, PLY, SPZ, SPLAT or SOG input. Output choices depend on the asset type. STL cannot store UVs or material assignments.
- Mesh conversion and automatic retopology are separate operations. Compare outlines, openings and seams before using a generated cage. Automatic retopology can distort details or produce intersections. Complex assemblies may fail quality checks and block export.
- CAD previews are tessellated. An exported mesh does not preserve a parametric feature tree or certify manufacturing tolerances.
- Model processing runs locally. To update from 1.1.2, open **About** and select **Check for Updates**. The updater checks GitHub for stable releases only. Third-party notices are included in the extracted folder.

[Report a problem](https://github.com/Kinestrand/Kinevert-X/issues) with the app version, Windows version, input format, settings and steps to reproduce it. Issues are public. Leave private models and personal paths out of reports.
