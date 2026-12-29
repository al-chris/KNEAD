# KNEAD

Build a rigged person from photos, dress the model using reference images, then animate it from a video. The final file is **`Performance.glb`**, ready to import into Blender.

**Recommended workflow** — Head → Body → Person → AI-assisted appearance → Motion → Performance. **Skip notebook 4.** Its clothing preset is tailored to one particular outfit and photo layout. Working directly on the rigged model gives you more control over garment shape, hair and likeness.

| Step | Run | Supply | Save |
| --- | --- | --- | --- |
| 1 | [Head](Head.ipynb) | One or more portraits | `Head.zip` |
| 2 | [Body](Body.ipynb) | One or more full-length photos | `Body.zip` |
| 3 | [Person](Person.ipynb) | `Head.zip` and `Body.zip` | `Person.zip` |
| 4 | AI assistant with Blender or 3D editing tools | `Person.zip` and reference images | `Dressed.glb` or `Dressed.zip` |
| 5 | [Motion](Motion.ipynb) | Dressed model and one video | `Animated.zip` |
| 6 | [Performance](Performance.ipynb) | `Animated.zip` and the same video | `Performance.zip` |

Already have the fitted model from this workspace? Start at **step 5** with `outputs/Dressed-fitted.zip`. To redo the clothing, start at **step 4** with `outputs/Person-final.zip`. These local files are excluded from Git.

## Set up Kaggle or Colab

Use a fresh session for each notebook. Enable internet for model downloads and select a GPU for Head and Body. Person runs on CPU. Motion and Performance track on CPU and can use CUDA for previews.

- **[Colab](https://colab.research.google.com/)** — Upload the notebook, leave the input directory blank and select all files for that step together when prompted.
- **[Kaggle](https://www.kaggle.com/code)** — Import the notebook and attach a private dataset. If you have several inputs, set `PHOTO_DIR` in steps 1–2 or `INPUT_DIR` in steps 3, 5 and 6 to the folder for that step. Keep only one model version and one video in each animation input folder.

Run cells in order, check the previews and download each ZIP before closing the session. Keep the ZIPs intact between steps. Use photos and video you have permission to process. Keep personal reference files in a private location such as the ignored `inputs/` directory. Clear notebook outputs before committing if they contain photos.

## 1. Fit the head

Use JPEG, PNG or WebP images of one person. Start with a sharp, evenly lit, neutral front portrait. Add left and right three-quarter views if available. A smile or open-mouth view can supply additional expression shapes. Check the input thumbnails for the correct person. Save `Head.zip`.

## 2. Fit the body

Use front-facing standing photos of the same person, with the camera level, arms slightly away from the torso and both feet visible. Set `HEIGHT_CM` to the person's height if known. The default is 170 cm. Check that the red dots land on the shoulders, hips, knees and ankles. Remove poorly tracked photos and rerun. Save `Body.zip`.

## 3. Join the head and body

Upload both ZIPs. Check the front and side overlays before exporting. The noses should overlap and point the same way. Both neck cuts should sit below the chin. Adjust `SIZE` and `OFFSET_MM` if necessary and rerun from the alignment cell.

Save `Person.zip`. Keep both `Person.glb` and `Person.npz` inside it. The GLB is the editable model. The NPZ holds the geometry, skin weights and shape keys used by the workflow.

## 4. Dress and texture the model with an AI assistant

Skip [Appearance](Appearance.ipynb). Use a model such as GPT-6.3 Astra or Claude Opus 5.6 in a session that can edit 3D files and inspect them in Blender. Give it `Person.zip` and one or more reference images. A clear portrait and a full outfit photo are a good start. Side and back views help with details hidden from the front. Specify which accessories to keep or omit.

Copy this prompt and adapt the appearance details.

> Edit the supplied rigged Person model using my photos. Match the face, skin tone, hair, garment silhouettes, fabrics and shoes. Omit glasses and the backpack, including straps and glasses visible in the face texture. Build separate geometry for loose clothing such as skirts. Bind it to the existing skeleton.
>
> Preserve the face geometry, neck join, scale, rest pose, all 163 bones, their names and hierarchy, skin weights and expression keys. Keep Nod_20 and Nod_40 on the first mesh. Preserve the original translation-based joint transforms and GLB layout used by Motion and Performance. Use embedded textures and uncompressed geometry. Avoid a generic Blender re-export that changes the skeleton or vertex attribute format.
>
> Inspect front, side and back views in Blender. Test a head turn, nod, arm raise and walking pose. Check for neck creases, fabric clipping and texture seams. Return the actual Dressed.glb and preview renders. If packaging a ZIP, name the model inside it Dressed.glb. Keep the original files unchanged.

Inspect the result in Blender using **File → Import → glTF 2.0** and Material Preview. Try a short clip in step 5 before processing a long recording. If you just want to test motion, step 5 also accepts the untextured `Person.zip`.

## 5. Animate the body

Supply the dressed GLB or ZIP and one MP4 or MOV. Use a fixed camera, start facing forward and keep the whole person visible. Record at high enough resolution to see the hands and mouth for step 6. Keep the original video unchanged.

Set `IN_PLACE=True` if you want to suppress screen-space hip travel. Check the pose preview for tracking errors. Save `Animated.zip` and note the source frame rate.

## 6. Add facial and finger motion

Upload `Animated.zip` and **the exact same untrimmed video**. A different start time or playback speed will shift the facial and hand motion out of sync. Review the detection percentages. If a mirrored recording swaps the hands, change `SWAP_HANDS` and rerun tracking.

Download `Performance.zip`, extract `Performance.glb` and import it into Blender. Set the scene frame rate to the source FPS and play the timeline. Lip motion comes from visible mouth movements. The GLB contains no audio. If needed, align the permitted audio track separately from frame 0.
