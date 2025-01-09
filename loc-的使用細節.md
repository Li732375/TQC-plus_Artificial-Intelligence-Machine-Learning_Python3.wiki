## 基本語法
1. `df.loc[row_labels]`
2. `df.loc[row_labels, column_labels]`
- row_labels: 指定要選擇的列、索引（第幾筆資料），可以是單個、列表或區間 (silce)。
- column_labels: 指定要選擇的行（欄位），可以是單個、列表或區間 (silce)。
> 由於並非所有表格的索引皆採用整數序列，有時可能是用時間日期、編碼作索引，索引之間 **可以重複索引值**，若想直接以整數順序取值，就得用 **iloc** 了。

## 範例的 DataFrame
```
import pandas as pd

df = pd.DataFrame({
    'Name': ['Alice', 'Bob'],
    'Age': [25, 30], 
    'Level': [1, 3]
})
```
> 冒號前的為欄位名稱，冒號後的為每筆資料對應該欄位下的值，索引會自動產生。

## 新增資料
```
df.loc[len(df)] = ['Charlie', 35, 4] # => 依據資料總數(資料長度)，從最後新增一筆資料

print(df)
print(df[:-1])

df.loc[8] = ['kali', 5, 6]
df.loc[-1] = ['Fick', 46, 3]
df.loc[6] = ['stanley', 64, 7]

print(df)
```
```
      Name  Age  Level
0    Alice   25      1
1      Bob   30      3
2  Charlie   35      4
    Name  Age  Level
0  Alice   25      1
1    Bob   30      3
       Name  Age  Level
 0    Alice   25      1
 1      Bob   30      3
 2  Charlie   35      4
 8     kali    5      6
-1     Fick   46      3
 6   stanley   64      7
```

## 重複索引值
```
df.loc[6] = ['jack', 9, 4]
print(df)
```
> 若新增時有重複的索引值，後者會取代前者
```
       Name  Age  Level
 0    Alice   25      1
 1      Bob   30      3
 2  Charlie   35      4
 8     kali    5      6
-1     Fick   46      3
 6     jack    9      4 # <= stanley   64      7 (哭 ~~~ 阿 ~
```

## 搜尋資料
### 選擇單一列
`print(df.loc[6])`
```
Name     jack
Age         9
Level       4
Name: 6, dtype: object
```
> 返回的結果是一個指定索引的資料，包含所有欄位的，資料型態轉為 Series。

### 選擇單一行和單一列
`print(df.loc[1, 'Name'])` 
```
Bob
```

### 選擇多個行和多個列
`print(df.loc[[1, -1, 8], ['Name', 'Age']])`
```
    Name  Age
 1   Bob   30
-1  Fick   46
 8  kali    5
```

### 指定條件形式
`print(df.loc[df[df.index % 2 == 0].index, ['Level', 'Name']])`
```
   Level     Name
0      1    Alice
2      4  Charlie
8      6     kali
6      4     jack
```

## 單純指定多個欄位
`print(df[['Name', 'Age']])`
> 不需要 loc
```
       Name  Age
 0    Alice   25
 1      Bob   30
 2  Charlie   35
 8     kali    5
-1     Fick   46
 6     jack    9
```

## 以下寫法皆報錯
`print(df.loc['Name'])`
> KeyError: 'Name' => 沒有索引名稱叫 'Name'

`print(df['Name', 'Age']) `
> KeyError: ('Name', 'Age') => 沒有索引名稱叫 '('Name', 'Age')'

`print(df.loc[['Name', 'Age']])`
> KeyError: "None of [Index(['Name', 'Age'], dtype='object')] are in the [index]" => ['Name', 'Age'] 皆與索引不匹配

`print(df.loc['Name', 'Age'])`
> KeyError: 'Name' => 沒有索引名稱叫 'Name'

## 結論：

1. loc 在 **搜尋** 指定資料時，僅有以下用法:
   - loc[指定已存在的資料索引]
   - loc[指定已存在的資料索引、索引區間 (silce)或 :, 指定欄位名稱或 :]
   > 找不到指定資料索引時，會導致報錯：'KeyError: 指定資料索引'

2. loc[不存在的資料索引] 僅限用於 **新增** 資料時，作為新資料指定索引值，若為 loc[存在的資料索引]，則會取代同索引的資料。
3. 新增資料後，預設並不會主動進行排序，會依據輸入順序往下延伸。
