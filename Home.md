Welcome to the frasam wiki!

# sam.cppについて（作成中...）

SAMはランダム効果を含むモデルのため、TMBで記述されています。そのファイルに与えているデータなどの構造について整理する

## DATA_XXX
  
- fleetTypes: data$obsで与えているfleet列のベクトル範囲を示している  
- sampleTimes: fleetTypes=2 (ft=1; 資源重量)の時に全減少係数zzにかける値。データが入手されるタイミングかと思われる。(ex. 漁期前/中/後 etc.)  
- nobs, obs: CAAと資源量指数の縦長データとその行数  
- keyLogB, keyLogQ: 各データ（CAAと資源量指標値）の各年齢について、べき乗パラメータbと比例定数qを指標値に考慮するかを決定するダミー変数。-1になっていれば考慮しない。ただしqについては、min.ageの年にだけ印がついていて、それで残りの年齢も反映される

