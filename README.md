# OurTaikoSeries-EnsoBattle

The content of the Enso Battle (演奏バトル) series of OurTaikoPlay: its pictures, sounds, baked
animations and story scripts. Private: do not publish or redistribute.

- Mounted in the game as a git submodule at
  `Packages/org.ourtaiko.series.ensobattle/Runtime/Resources/EnsoBattle/`. The series' code lives in
  the game repository (`Packages/org.ourtaiko.series.ensobattle/Runtime/*.cs`); without this
  folder the game builds and runs, and has no story/battle mode.
- `content.json` names the series and the content version the game's code expects
  (`EnsoBattleSeries.ContentVersion`). Raise both together when code and content must change together.
- Made by the game's importer (`Documentation/import-yataidon-enso.py`) from the PyTaikoGreen skin of
  YataiDON; `result/boss_portrait_*.png` are cut by the importer from the bosses' battle pictures.
  Every `.meta` beside a file is Unity's: keep them, their GUIDs are what the game's assets refer to.
- No Git LFS: files are plain git objects.
