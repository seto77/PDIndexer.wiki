## PDI.File関数
### PDI.File.GetFileName()
 - ファイルダイアログが開きます。単一のファイルを選択すると、ファイル名(フルパス)を返します。
### PDI.File.GetFileNames()
 - ファイルダイアログが開きます。複数のファイルを選択すると、それらのファイル名(フルパス)を配列として返します。
### PDI.File.GetDirectoryPath(string filename)
 - フルパスのファイル名を引数として、そのファイルのパスを返します。
### PDI.File.ReadProfiles(string filename)

### PDI.File.SaveProfiles(string filename)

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

