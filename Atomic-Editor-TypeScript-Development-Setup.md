
1. Build the Atomic Editor from source.  This isn't as scary as it may sound using these [simple one line instructions](Building-Atomic---The-Quick-and-Easy-Way).

  On Windows: 

  [[images/repo/cookbook/build_editor_win.png]]

  On macOS/Linux:

  [[images/repo/cookbook/build_editor_mac.png]]

2. In your local source tree, open *AtomicGameEngine*/Script/tsconfig.json and find the line

  ```json
"outDir": "../Artifacts/Build/Resources/EditorData/AtomicEditor/EditorScripts",
```

3. Depending on your platform change this line to:

  **Windows/Linux**

  ```json
"outDir": "../Artifacts/AtomicEditor/Resources/EditorData/AtomicEditor/EditorScripts",
```

  **macOS** -

  ```json
"outDir": "../Artifacts/AtomicEditor/AtomicEditor.app/Contents/Resources/EditorData/AtomicEditor/EditorScripts",
```

4. Open the *AtomicGameEngine*/Script folder in VSCode
