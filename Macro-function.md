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
 - text変数に格納された文字列を、filename(フルパス)で保存します。filenameを省略した場合は、ファイルセーブダイアログが開きます。

## PDI.Drawing関数
### PDI.Drawing.SetBounds(int StartX, int EndX, int StartY, int EndY)
 - プロファイルの表示領域(X軸方向の上限/下限とY軸方向の上限/上限)を設定します。
### PDI.Drawing.StartX # Set/get starting (left-side) value of X in drawing bounds.
 - X軸の表示上の下限を設定/取得します。
### PDI.Drawing.EndX # Set/get ending (right-side) value of X in drawing bounds.
 - X軸の表示上の上限を設定/取得します。
### PDI.Drawing.StartY # Set/get starting (top) value of Y in drawing bounds
 - Y軸の表示上の下限を設定/取得します。
### PDI.Drawing.EndY # Set/get ending (bottom) value of Y in drawing bounds.
 - Y軸の表示上の上限を設定/取得します。
### PDI.Drawing.MinimumX #Set/get minimum value of X
 - X軸の下限を設定/取得します。
### PDI.Drawing.MaximumX #Set/get maximum value of X
 - X軸の上限を設定/取得します。
### PDI.Drawing.MinimumY #Set/get minimum value of Y
 - Y軸の下限を設定/取得します。
### PDI.Drawing.MaximumY #Set/get maximum value of Y
 - Y軸の上限を設定/取得します。

## PDI.Crystal関数
### PDI.Crystal.Name
 - 現在選択している結晶の名前を取得/設定します。
### PDI.Crystal.CellVolume
 - 現在選択している結晶の体積 (Å^3)を取得します。
### PDI.Crystal.Pressure(float CellVolume)
 - 現在選択している結晶の圧力を取得します。有効な値を得るためには、その結晶のEOSが正しく設定されている必要があります。
### PDI.Crystal.CellA
 - 現在選択している結晶の格子定数 a (Å)を取得します。
### PDI.Crystal.CellB
 - 現在選択している結晶の格子定数 b (Å)を取得します。
### PDI.Crystal.CellC 
 - 現在選択している結晶の格子定数 c (Å)を取得します。
### PDI.Crystal.CellAlpha
 - 現在選択している結晶の格子定数 α (°)を取得します。
### PDI.Crystal.CellBeta
 - 現在選択している結晶の格子定数 β (°)を取得します。
### PDI.Crystal.CellGamma
 - 現在選択している結晶の格子定数 γ (°)を取得します。

## PDI.CrystalList関数
### PDI.CrystalList.Open() # Open 'Crystal List' window'.");
 - 結晶リストウィンドウを開きます。
### PDI.CrystalList.Close() # Close 'Crystal List' window'.");
 - 結晶リストウィンドウを閉じます。
### PDI.CrystalList.Count
 - 結晶リスト中の結晶の総数を取得します。
### PDI.CrystalList.SelectedName
 - 現在選択している結晶の名前を取得します。
### PDI.CrystalList.SelectedIndex 
 - 現在選択している結晶の番号を取得します。あるいは番号を代入して選択結晶を変更します。
### PDI.CrystalList.Select(int index) 
 - index番目の結晶を選択します。
### PDI.CrystalList.Check(int index)
 - index番目の結晶をチェックします。indexを省略した場合は、現在選択されている結晶をチェックします。
### PDI.CrystalList.Uncheck(int index)
 - index番目の結晶をアンチェックします。indexを省略した場合は、現在選択されている結晶をアンチェックします。
