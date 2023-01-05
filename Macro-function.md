## PDI.File関数
### PDI.File.GetFileName()
  ファイルダイアログが開くので、ファイルを選択すると、ファイル名(フルパス)が返ります。
___
### PDI.File.GetFileNames()
  ファイルダイアログが開くので、ファイルを複数選択すると、それらのファイル名(フルパス)が配列として返ります。
___
### PDI.File.GetDirectoryPath(string filename)

PDI.File.ReadProfiles(string filename)
PDI.File.SaveProfiles(string filename)

PDI.File.ReadCrystals(string filename)
PDI.File.SaveCrystals(string filename)

PDI.File.SaveMetafile(string filename)

PDI.File.SaveText(string text, string filename)

# PDI.Drawing関数
PDI.Drawing.SetBounds(int StartX, int EndX, int StartY, int EndY)
PDI.Drawing.StartX # Set/get starting (left-side) value of X in drawing bounds.
PDI.Drawing.EndX # Set/get ending (right-side) value of X in drawing bounds.
PDI.Drawing.StartY # Set/get starting (top) value of Y in drawing bounds
PDI.Drawing.EndY # Set/get ending (bottom) value of Y in drawing bounds.

PDI.Drawing.MaximumX #Set/get maximum value of X
PDI.Drawing.MaximumY #Set/get maximum value of Y
PDI.Drawing.MinimumX #Set/get minimum value of X
PDI.Drawing.MinimumY #Set/get minimum value of Y

