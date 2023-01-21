## PDI.File関数
### PDI.File.GetFileName()
 - ファイルダイアログが開きます。単一のファイルを選択すると、ファイル名(フルパス)を返します。
### PDI.File.GetFileNames()
 - ファイルダイアログが開きます。複数のファイルを選択すると、それらのファイル名(フルパス)を配列として返します。
### PDI.File.GetDirectoryPath(string filename)
 - フルパスのファイル名を引数として、そのファイル置かれているディレクトリパスを返します。
### PDI.File.ReadProfiles(string filename)
 - フルパスのファイル名を引数として、そのファイルをプロファイルとして開きます。filenameを省略した場合は、ファイルオープンダイアログが開きます。
### PDI.File.SaveProfiles(string filename)
 - フルパスのファイル名を引数として、現在のプロファイルを保存します。filenameを省略した場合は、ファイルセーブダイアログが開きます。
### PDI.File.ReadCrystals(string filename)
 - フルパスのファイル名を引数として、そのファイルを結晶リストとして開きます。filenameを省略した場合は、ファイルオープンダイアログが開きます。
### PDI.File.SaveCrystals(string filename)
 - フルパスのファイル名を引数として、現在の結晶リストを保存します。filenameを省略した場合は、ファイルセーブダイアログが開きます。
### PDI.File.SaveMetafile(string filename)
 - フルパスのファイル名を引数として、現在の表示されているプロファイルや結晶ピークをメタファイルとして保存します。filenameを省略した場合は、ファイルセーブダイアログが開きます。
### PDI.File.SaveText(string text, string filename)
 - フルパスのファイル名を引数として、現在の結晶リストを保存します。filenameを省略した場合は、ファイルセーブダイアログが開きます。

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

